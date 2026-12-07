
<script>
    import { onMount, onDestroy } from 'svelte';
    import AudioVisualizer from '#lib/AudioVisualizer.svelte';

    import {
        AudioLines, Video, VideoOff, Mic, MicOff,
        ShieldCheck, Circle, Square, Download,
        FolderOpen, AlertCircle, Trash2, Pause,
        Play, Clock, Pencil, Check, X, HardDrive,
        Settings, Monitor
    } from 'lucide-svelte';

    // Kamera und Mikrofon

    /** @type {HTMLVideoElement | undefined} */
    let video;

    /** @type {MediaStream | null} */
    let stream = $state(null);

    let error = $state('');
    let mode = $state('video');
    let starting = $state(false);
    let destroyed = false;

    // Geräteauswahl

    /** @type {MediaDeviceInfo[]} */
    let cameras = $state([]);

    /** @type {MediaDeviceInfo[]} */
    let microphones = $state([]);

    let cameraId = $state('');
    let microphoneId = $state('');
    let deviceError = $state('');
    let refreshing = $state(false);

    // Videoqualität

    let quality = $state(720);
    let resolution = $state('');
    let fps = $state(0);

    const qualities = [
        { height: 480, width: 854, name: 'Standard' },
        { height: 720, width: 1280, name: 'HD' },
        { height: 1080, width: 1920, name: 'Full HD' }
    ];

    // MediaRecorder

    /** @type {MediaRecorder | undefined} */
    let recorder;

    /** @type {Blob[]} */
    let chunks = [];

    let recording = $state(false);
    let paused = $state(false);
    let processing = $state(false);

    // Aufnahmebibliothek

    /**
     * @typedef {{
     * id: string,
     * name: string,
     * mode: string,
     * url: string,
     * format: string,
     * size: number,
     * duration: number,
     * date: Date,
     * resolution: string,
     * fps: number
     * }} Recording
     */

    /** @type {Recording[]} */
    let recordings = $state([]);

    /** @type {string | null} */
    let editingId = $state(null);

    let newName = $state('');

    let totalSize = $derived(
        recordings.reduce((sum, item) => sum + item.size, 0)
    );

    // Timer

    let seconds = $state(0);

    /** @type {ReturnType<typeof setInterval> | undefined} */
    let timer;

    let startedAt = 0;
    let elapsed = 0;

    // Aktueller Status

    let status = $derived(
        processing ? 'Processing' :
        paused ? 'Paused' :
        recording ? 'Recording' :
        starting ? 'Connecting' :
        stream ? 'Ready' : 'Standby'
    );

    // Zeit formatieren

    /** @param {number} seconds */
    function formatTime(seconds) {
        const h = Math.floor(seconds / 3600);
        const m = Math.floor(seconds / 60) % 60;
        const s = seconds % 60;

        return [h, m, s]
            .map(n => String(n).padStart(2, '0'))
            .join(':');
    }

    // Dateigröße formatieren

    /** @param {number} bytes */
    function formatSize(bytes) {
        if (bytes < 1024) {
            return bytes + ' B';
        }

        if (bytes < 1024 * 1024) {
            return (bytes / 1024).toFixed(2) + ' KB';
        }

        return (bytes / 1024 / 1024).toFixed(2) + ' MB';
    }

    // Timer starten

    function startTimer() {
        startedAt = performance.now();

        timer = setInterval(() => {
            seconds = Math.floor(
                (elapsed + performance.now() - startedAt) / 1000
            );
        }, 200);
    }

    // Timer stoppen

    function stopTimer() {
        if (timer !== undefined) {
            elapsed += performance.now() - startedAt;
            seconds = Math.floor(elapsed / 1000);

            clearInterval(timer);
            timer = undefined;
        }
    }

    // Verfügbare Geräte ermitteln

    async function refreshDevices() {
        if (!navigator.mediaDevices?.enumerateDevices || refreshing) {
            return;
        }

        refreshing = true;
        deviceError = '';

        try {
            const devices = await navigator.mediaDevices.enumerateDevices();

            if (destroyed) return;

            cameras = devices.filter(
                device => device.kind === 'videoinput' && device.deviceId
            );

            microphones = devices.filter(
                device => device.kind === 'audioinput' && device.deviceId
            );

            if (!cameras.some(device => device.deviceId === cameraId)) {
                cameraId = '';
            }

            if (!microphones.some(device => device.deviceId === microphoneId)) {
                microphoneId = '';
            }

        } catch {
            deviceError = 'Could not list devices.';
        } finally {
            refreshing = false;
        }
    }

    // Geräte beim Öffnen der Seite laden

    onMount(() => {
        const devices = navigator.mediaDevices;

        if (!devices) return;

        void refreshDevices();

        devices.addEventListener('devicechange', refreshDevices);

        return () => {
            devices.removeEventListener('devicechange', refreshDevices);
        };
    });

    // Verständliche Fehlermeldungen

    /** @param {unknown} cause */
    function mediaError(cause) {
        const name = cause instanceof Error ? cause.name : '';

        switch (name) {
            case 'NotAllowedError':
                return 'Permission denied. Allow camera or microphone access in your browser settings.';

            case 'NotFoundError':
                return 'No matching camera or microphone found.';

            case 'NotReadableError':
                return 'The device is unavailable or being used by another application.';

            case 'OverconstrainedError':
                return 'The selected device or settings are unavailable. Try the default device.';

            default:
                return 'Could not access your camera or microphone.';
        }
    }

    // Kamera und Mikrofon starten

    async function startMedia() {
        if (starting || stream || destroyed) return;

        error = '';

        if (!navigator.mediaDevices?.getUserMedia) {
            error = 'Media access requires HTTPS or localhost and a supported browser.';
            return;
        }

        starting = true;

        try {
            const selected = qualities.find(
                item => item.height === quality
            ) || qualities[1];

            const newStream = await navigator.mediaDevices.getUserMedia({

                video: mode === 'video'
                    ? {
                        width: { ideal: selected.width },
                        height: { ideal: selected.height },
                        frameRate: { ideal: 30 },

                        ...(cameraId
                            ? { deviceId: { exact: cameraId } }
                            : {})
                    }
                    : false,

                audio: microphoneId
                    ? { deviceId: { exact: microphoneId } }
                    : true
            });

            if (destroyed) {
                newStream.getTracks().forEach(track => track.stop());
                return;
            }

            stream = newStream;

            if (mode === 'video') {

                if (video) {
                    video.srcObject = stream;
                }

                const settings = newStream
                    .getVideoTracks()[0]
                    .getSettings();

                resolution = settings.width && settings.height
                    ? `${settings.width} × ${settings.height}`
                    : 'Unknown';

                fps = Math.round(settings.frameRate || 0);
            }

            void refreshDevices();

        } catch (cause) {
            stopMedia();
            error = mediaError(cause);

        } finally {
            starting = false;
        }
    }

    // Kamera und Mikrofon stoppen

    function stopMedia() {
        if (stream) {
            stream.getTracks().forEach(track => track.stop());
            stream = null;
        }

        if (video) {
            video.srcObject = null;
        }

        resolution = '';
        fps = 0;
    }

    // Aufnahme starten

    function startRecording() {
        if (!stream || recording || processing) return;

        try {
            error = '';
            chunks = [];
            seconds = 0;
            elapsed = 0;
            paused = false;

            if (typeof MediaRecorder === 'undefined') {
                error = 'Recording is not supported by this browser.';
                return;
            }

            const activeRecorder = new MediaRecorder(stream);

            recorder = activeRecorder;

            // Aufgenommene Daten sammeln

            activeRecorder.ondataavailable = (event) => {
                if (event.data.size > 0) {
                    chunks.push(event.data);
                }
            };

            // Fehlerbehandlung

            activeRecorder.onerror = () => {
                processing = true;
                error = 'An error occurred during recording.';
                stopTimer();
            };

            // Fertige Aufnahme speichern

            activeRecorder.onstop = () => {
                stopTimer();

                recording = false;
                paused = false;
                processing = false;

                if (destroyed) return;

                const blob = new Blob(chunks, {
                    type: activeRecorder.mimeType || chunks[0]?.type
                });

                chunks = [];

                if (blob.size === 0) {
                    error = 'The recording is empty.';
                    return;
                }

                // Dateiformat bestimmen

                let format;

                if (blob.type.includes('mp4')) {
                    format = mode === 'video' ? 'MP4' : 'M4A';

                } else if (blob.type.includes('ogg')) {
                    format = 'OGG';

                } else {
                    format = 'WEBM';
                }

                // Neue Aufnahme erstellen

                const item = {
                    id: crypto.randomUUID(),

                    name: mode === 'video'
                        ? 'Video recording'
                        : 'Audio recording',

                    mode,
                    url: URL.createObjectURL(blob),
                    format,
                    size: blob.size,
                    duration: seconds,
                    date: new Date(),

                    resolution: mode === 'video' ? resolution : '',
                    fps: mode === 'video' ? fps : 0
                };

                recordings = [item, ...recordings];
            };

            activeRecorder.start();

            recording = true;

            startTimer();

        } catch {
            error = 'Could not start recording.';
        }
    }

    // Aufnahme pausieren oder fortsetzen

    function togglePause() {
        if (!recorder || processing) return;

        if (recorder.state === 'recording') {
            recorder.pause();
            paused = true;

            stopTimer();

        } else if (recorder.state === 'paused') {
            recorder.resume();
            paused = false;

            startTimer();
        }
    }

    // Aufnahme stoppen

    function stopRecording() {
        if (recorder && recorder.state !== 'inactive') {
            recorder.stop();

            stopTimer();

            processing = true;
        }
    }

    // Aufnahme umbenennen

    /** @param {Recording} item */
    function startRename(item) {
        editingId = item.id;
        newName = item.name;
    }

    /** @param {Recording} item */
    function saveRename(item) {
        if (newName.trim()) {
            item.name = newName.trim();
        }

        editingId = null;
    }

    // Einzelne Aufnahme löschen

    /** @param {Recording} item */
    function deleteRecording(item) {
        URL.revokeObjectURL(item.url);

        recordings = recordings.filter(
            recording => recording.id !== item.id
        );

        if (editingId === item.id) {
            editingId = null;
        }
    }

    // Alle Aufnahmen löschen

    function clearRecordings() {
        recordings.forEach(item => {
            URL.revokeObjectURL(item.url);
        });

        recordings = [];
        editingId = null;
    }

    function confirmClear() {
        if (confirm('Delete all recordings?')) {
            clearRecordings();
        }
    }

    // Ressourcen freigeben

    onDestroy(() => {
        destroyed = true;

        stopRecording();
        stopTimer();
        stopMedia();
        clearRecordings();
    });
</script>

<svelte:head>
    <title>Media Studio — Recording Workspace</title>

    <meta
        name="description"
        content="Record, preview and download audio and video."
    />
</svelte:head>

<div class="min-h-screen bg-zinc-950 text-zinc-100">

    <!-- Navigation -->

    <header class="border-b border-zinc-800">

        <div class="max-w-6xl mx-auto px-4 sm:px-6 py-5 flex items-center justify-between gap-4">

            <div class="flex items-center gap-3">

                <div class="bg-violet-600 p-3 rounded-xl">
                    <AudioLines size={25} />
                </div>

                <div>
                    <h1 class="text-xl font-bold">Media Studio</h1>

                    <p class="text-xs text-zinc-500">
                        Recording workspace
                    </p>
                </div>

            </div>

            <div class="hidden sm:flex items-center gap-2 text-emerald-400 text-sm">
                <ShieldCheck size={18} />
                Local & Private
            </div>

        </div>

    </header>

    <main class="max-w-6xl mx-auto px-4 sm:px-6 py-8 sm:py-10">

        <!-- Seitentitel -->

        <div class="mb-8">

            <p class="text-violet-400 text-xs font-semibold tracking-widest uppercase mb-3">
                Recording Studio
            </p>

            <h2 class="text-3xl sm:text-4xl font-bold mb-2">
                Create something great.
            </h2>

            <p class="text-zinc-500">
                Capture your moments. Record, preview and download.
            </p>

        </div>

        <!-- Dashboard -->

        <div class="grid lg:grid-cols-3 gap-6">

            <!-- Aufnahmebereich -->

            <section class="lg:col-span-2 bg-zinc-900 border border-zinc-800 rounded-2xl p-4 sm:p-6 min-w-0">

                <h3 class="text-lg font-semibold mb-5">
                    New recording
                </h3>

                <!-- Aufnahmemodus -->

                <div class="grid grid-cols-2 gap-2 bg-zinc-950 p-1.5 rounded-xl mb-6">

                    <button
                        onclick={() => mode = 'video'}
                        disabled={!!stream || starting || recording || processing}
                        aria-pressed={mode === 'video'}
                        class="flex items-center justify-center gap-2 py-3 rounded-lg transition
                        {mode === 'video'
                            ? 'bg-violet-600 text-white'
                            : 'text-zinc-400 hover:bg-zinc-800'}"
                    >
                        <Video size={19} />
                        Video
                    </button>

                    <button
                        onclick={() => mode = 'audio'}
                        disabled={!!stream || starting || recording || processing}
                        aria-pressed={mode === 'audio'}
                        class="flex items-center justify-center gap-2 py-3 rounded-lg transition
                        {mode === 'audio'
                            ? 'bg-violet-600 text-white'
                            : 'text-zinc-400 hover:bg-zinc-800'}"
                    >
                        <Mic size={19} />
                        Audio
                    </button>

                </div>

                <!-- Statusanzeige -->

                <div class="flex items-center justify-between mb-3 text-sm">

                    <div class="flex items-center gap-2">

                        <span class="w-2.5 h-2.5 rounded-full
                            {processing ? 'bg-blue-500' :
                            paused ? 'bg-amber-500' :
                            recording ? 'bg-red-500 animate-pulse' :
                            stream ? 'bg-emerald-500' : 'bg-zinc-500'}">
                        </span>

                        <span class="text-zinc-400">
                            {status}
                        </span>

                    </div>

                    <span class="text-zinc-500 text-xs">
                        {mode === 'video'
                            ? 'Camera + Microphone'
                            : 'Microphone only'}
                    </span>

                </div>

                <!-- Live-Vorschau -->

                <div class="relative aspect-video min-h-60 bg-zinc-950 rounded-xl overflow-hidden">

                    {#if mode === 'video'}

                        <video
                            bind:this={video}
                            autoplay
                            muted
                            playsinline
                            class="w-full h-full object-contain"
                        ></video>

                    {/if}

                    <!-- Audio Visualizer -->

                    {#if mode === 'audio' && stream}

                        <div class="absolute inset-0 flex items-center justify-center">

                            <AudioVisualizer {stream} />

                        </div>

                    {:else if !stream}

                        <div class="absolute inset-0 flex flex-col items-center justify-center gap-4">

                            <div class="bg-zinc-800 rounded-full p-5 text-zinc-400">

                                {#if mode === 'video'}
                                    <VideoOff size={32} />
                                {:else}
                                    <MicOff size={32} />
                                {/if}

                            </div>

                            <p class="font-medium">

                                {starting
                                    ? 'Connecting to device...'
                                    : mode === 'video'
                                        ? 'Your camera is off'
                                        : 'Your microphone is off'}

                            </p>

                            <p class="text-zinc-500 text-xs text-center px-4">
                                Enable your device to start recording
                            </p>

                        </div>

                    {/if}

                    <!-- Aufnahmeindikator -->

                    {#if recording && !processing}

                        <div class="absolute top-4 left-4 px-3 py-1.5 rounded-md text-xs font-semibold flex items-center gap-2
                            {paused ? 'bg-amber-600' : 'bg-red-600'}">

                            {#if paused}

                                <Pause size={13} />
                                PAUSED

                            {:else}

                                <span class="w-2 h-2 rounded-full bg-white animate-pulse"></span>
                                REC

                            {/if}

                        </div>

                    {/if}

                    <!-- Live-Audio-Anzeige -->

                    {#if stream && mode === 'audio'}

                        <div class="absolute top-4 right-4 bg-violet-500/10 text-violet-400 px-3 py-1.5 rounded-lg text-xs font-medium">
                            LIVE AUDIO
                        </div>

                    {/if}

                    <!-- Videoauflösung -->

                    {#if stream && mode === 'video'}

                        <div class="absolute bottom-4 right-4 bg-black/70 px-3 py-1.5 rounded-lg text-xs">

                            {resolution}

                            {#if fps}
                                · {fps} FPS
                            {/if}

                        </div>

                    {/if}

                </div>

                <!-- Aufnahmetimer -->

                <div class="text-center mt-6">

                    <p class="text-xs uppercase tracking-widest text-zinc-500 mb-2">
                        Recording duration
                    </p>

                    <p class="text-4xl sm:text-5xl font-mono tabular-nums tracking-wider
                        {paused ? 'text-amber-400' :
                        recording ? 'text-red-400' : 'text-white'}">

                        {formatTime(seconds)}

                    </p>

                </div>

                <!-- Aufnahme-Steuerung -->

                <div class="flex items-center justify-center gap-3 sm:gap-5 mt-6">

                    <!-- Gerät aktivieren -->

                    <button
                        onclick={() => stream ? stopMedia() : startMedia()}
                        disabled={recording || starting || processing}
                        aria-label={stream ? 'Disable device' : 'Enable device'}
                        title={stream ? 'Disable device' : 'Enable device'}
                        class="w-11 h-11 sm:w-12 sm:h-12 rounded-full bg-zinc-800 hover:bg-zinc-700 flex items-center justify-center transition disabled:opacity-30"
                    >

                        {#if mode === 'video'}

                            {#if stream}
                                <Video size={21} />
                            {:else}
                                <VideoOff size={21} />
                            {/if}

                        {:else}

                            {#if stream}
                                <Mic size={21} />
                            {:else}
                                <MicOff size={21} />
                            {/if}

                        {/if}

                    </button>

                    <!-- Aufnahme starten -->

                    <button
                        onclick={startRecording}
                        disabled={!stream || recording || processing}
                        aria-label="Start recording"
                        title="Start recording"
                        class="w-16 h-16 border-2 border-zinc-600 rounded-full flex items-center justify-center hover:border-red-500 transition disabled:opacity-30"
                    >
                        <Circle size={44} fill="#ef4444" stroke="#ef4444" />
                    </button>

                    <!-- Pause und Resume -->

                    <button
                        onclick={togglePause}
                        disabled={!recording || processing}
                        aria-label={paused ? 'Resume recording' : 'Pause recording'}
                        title={paused ? 'Resume recording' : 'Pause recording'}
                        class="w-11 h-11 sm:w-12 sm:h-12 rounded-full flex items-center justify-center transition disabled:opacity-30
                        {paused
                            ? 'bg-amber-500 text-black'
                            : 'bg-zinc-800 hover:bg-zinc-700'}"
                    >

                        {#if paused}
                            <Play size={21} fill="currentColor" />
                        {:else}
                            <Pause size={21} fill="currentColor" />
                        {/if}

                    </button>

                    <!-- Aufnahme stoppen -->

                    <button
                        onclick={stopRecording}
                        disabled={!recording || processing}
                        aria-label="Stop recording"
                        title="Stop recording"
                        class="w-11 h-11 sm:w-12 sm:h-12 rounded-full bg-zinc-800 hover:bg-zinc-700 flex items-center justify-center transition disabled:opacity-30"
                    >
                        <Square size={19} fill="currentColor" />
                    </button>

                </div>

                <p class="text-center text-zinc-500 text-xs mt-4">
                    Enable device · Record · Pause · Stop
                </p>

                <!-- Fehlermeldung -->

                {#if error}

                    <div
                        role="alert"
                        class="mt-5 bg-red-500/10 border border-red-500/20 text-red-400 p-4 rounded-xl flex items-center gap-3 text-sm"
                    >
                        <AlertCircle size={20} />
                        {error}
                    </div>

                {/if}

            </section>

            <!-- Seitenbereich -->

            <aside class="space-y-6 min-w-0">

                <!-- NEU: Geräteauswahl -->

                <section class="bg-zinc-900 border border-zinc-800 rounded-2xl p-6">

                    <div class="flex items-center justify-between gap-3 mb-5">

                        <div class="flex items-center gap-3">
                            <Settings size={21} class="text-violet-400" />

                            <h3 class="font-semibold">
                                Input devices
                            </h3>
                        </div>

                        <button
                            onclick={refreshDevices}
                            disabled={refreshing || starting}
                            class="text-xs text-violet-400 hover:text-violet-300 disabled:opacity-50"
                        >
                            {refreshing ? 'Loading...' : 'Refresh'}
                        </button>

                    </div>

                    <!-- Kamera auswählen -->

                    {#if mode === 'video'}

                        <label class="block text-sm text-zinc-400 mb-4">

                            <span class="flex items-center gap-2">
                                <Video size={16} />
                                Camera
                            </span>

                            <select
                                bind:value={cameraId}
                                disabled={!!stream || starting || processing}
                                class="block w-full mt-2 bg-zinc-950 border border-zinc-700 rounded-lg p-2.5 text-zinc-100 disabled:opacity-50"
                            >

                                <option value="">
                                    Default camera
                                </option>

                                {#each cameras as device, i}

                                    <option value={device.deviceId}>
                                        {device.label || `Camera ${i + 1}`}
                                    </option>

                                {/each}

                            </select>

                        </label>

                    {/if}

                    <!-- Mikrofon auswählen -->

                    <label class="block text-sm text-zinc-400">

                        <span class="flex items-center gap-2">
                            <Mic size={16} />
                            Microphone
                        </span>

                        <select
                            bind:value={microphoneId}
                            disabled={!!stream || starting || processing}
                            class="block w-full mt-2 bg-zinc-950 border border-zinc-700 rounded-lg p-2.5 text-zinc-100 disabled:opacity-50"
                        >

                            <option value="">
                                Default microphone
                            </option>

                            {#each microphones as device, i}

                                <option value={device.deviceId}>
                                    {device.label || `Microphone ${i + 1}`}
                                </option>

                            {/each}

                        </select>

                    </label>

                    <p class="text-xs text-zinc-500 mt-4">

                        {stream
                            ? 'Disable your device before changing inputs.'
                            : 'Device names may appear after granting access.'}

                    </p>

                    {#if deviceError}

                        <p role="alert" class="text-xs text-red-400 mt-2">
                            {deviceError}
                        </p>

                    {/if}

                </section>

                <!-- Videoeinstellungen -->

                {#if mode === 'video'}

                    <section class="bg-zinc-900 border border-zinc-800 rounded-2xl p-6">

                        <div class="flex items-center gap-3 mb-5">

                            <Settings size={21} class="text-violet-400" />

                            <h3 class="font-semibold">
                                Recording settings
                            </h3>

                        </div>

                        <p class="text-xs uppercase tracking-wider text-zinc-500 mb-3">
                            Video quality
                        </p>

                        <div class="space-y-2">

                            {#each qualities as item}

                                <button
                                    onclick={() => quality = item.height}
                                    disabled={!!stream || starting}
                                    aria-pressed={quality === item.height}
                                    class="w-full flex items-center gap-3 text-left p-3 rounded-xl border transition disabled:opacity-60
                                    {quality === item.height
                                        ? 'border-violet-500 bg-violet-500/10'
                                        : 'border-zinc-800 bg-zinc-950 hover:border-zinc-600'}"
                                >

                                    <Monitor size={21} class="text-violet-400" />

                                    <div class="flex-1">

                                        <p class="text-sm font-medium">
                                            {item.height}p — {item.name}
                                        </p>

                                        <p class="text-xs text-zinc-500 mt-1">
                                            {item.width} × {item.height}
                                        </p>

                                    </div>

                                    {#if quality === item.height}
                                        <Check size={17} class="text-violet-400" />
                                    {/if}

                                </button>

                            {/each}

                        </div>

                        {#if stream}

                            <p class="text-xs text-zinc-500 mt-4">
                                Disable your camera to change quality.
                            </p>

                        {/if}

                    </section>

                {:else}

                    <!-- Audioeinstellungen -->

                    <section class="bg-zinc-900 border border-zinc-800 rounded-2xl p-6">

                        <div class="flex items-center gap-3 mb-5">

                            <AudioLines size={21} class="text-violet-400" />

                            <h3 class="font-semibold">
                                Audio visualization
                            </h3>

                        </div>

                        <p class="text-zinc-500 text-sm leading-relaxed">
                            Monitor your microphone signal in real time
                            using the Web Audio API.
                        </p>

                        <div class="flex items-center justify-between mt-5 text-sm">

                            <span class="text-zinc-500">
                                Visualizer
                            </span>

                            <span class={stream ? 'text-emerald-400' : 'text-zinc-500'}>
                                {stream ? 'Enabled' : 'Inactive'}
                            </span>

                        </div>

                        <div class="flex items-center justify-between mt-4 text-sm">

                            <span class="text-zinc-500">
                                Frequency bars
                            </span>

                            <span>40</span>

                        </div>

                    </section>

                {/if}

                <!-- Session Information -->

                <section class="bg-zinc-900 border border-zinc-800 rounded-2xl p-6">

                    <h3 class="font-semibold mb-5">
                        Session information
                    </h3>

                    <div class="space-y-4 text-sm">

                        <div class="flex justify-between gap-2">

                            <span class="text-zinc-500">Mode</span>

                            <span>
                                {mode === 'video' ? 'Video' : 'Audio'}
                            </span>

                        </div>

                        <div class="flex justify-between gap-2">

                            <span class="text-zinc-500">Camera</span>

                            <span class={stream && mode === 'video'
                                ? 'text-emerald-400'
                                : 'text-zinc-500'}>

                                {stream && mode === 'video'
                                    ? 'Active'
                                    : 'Inactive'}

                            </span>

                        </div>

                        <div class="flex justify-between gap-2">

                            <span class="text-zinc-500">Microphone</span>

                            <span class={stream
                                ? 'text-emerald-400'
                                : 'text-zinc-500'}>

                                {stream ? 'Active' : 'Inactive'}

                            </span>

                        </div>

                        {#if mode === 'video'}

                            <div class="border-t border-zinc-800 pt-4 flex justify-between gap-2">

                                <span class="text-zinc-500">
                                    Selected quality
                                </span>

                                <span>{quality}p</span>

                            </div>

                            <div class="flex justify-between gap-2">

                                <span class="text-zinc-500">
                                    Actual resolution
                                </span>

                                <span>{resolution || '—'}</span>

                            </div>

                            <div class="flex justify-between gap-2">

                                <span class="text-zinc-500">
                                    Frame rate
                                </span>

                                <span>
                                    {fps ? `${fps} FPS` : '—'}
                                </span>

                            </div>

                        {/if}

                        <div class="flex justify-between gap-2">

                            <span class="text-zinc-500">Format</span>

                            <span>Automatic</span>

                        </div>

                        <div class="flex justify-between gap-2">

                            <span class="text-zinc-500">Duration</span>

                            <span class="font-mono">
                                {formatTime(seconds)}
                            </span>

                        </div>

                    </div>

                </section>

                <!-- Datenschutz -->

                <section class="bg-zinc-900 border border-zinc-800 rounded-2xl p-6">

                    <div class="flex items-center gap-3 mb-3">

                        <ShieldCheck size={22} class="text-emerald-400" />

                        <h3 class="font-semibold">
                            Privacy first
                        </h3>

                    </div>

                    <p class="text-zinc-500 text-sm leading-relaxed">
                        Your recordings stay in your browser.
                        Nothing is uploaded to a server.
                        Download your recordings before closing this page.
                    </p>

                </section>

            </aside>

        </div>

        <!-- Aufnahmebibliothek -->

        <section class="mt-10">

            <div class="flex flex-wrap items-center justify-between gap-4 mb-6">

                <div>

                    <h2 class="text-2xl font-semibold">
                        Your recordings
                    </h2>

                    <p class="text-zinc-500 text-sm mt-1">
                        Manage your captured moments.
                    </p>

                </div>

                {#if recordings.length > 0}

                    <button
                        onclick={confirmClear}
                        class="flex items-center gap-2 bg-zinc-800 hover:bg-red-500/20 hover:text-red-400 px-4 py-2.5 rounded-xl text-sm transition"
                    >
                        <Trash2 size={17} />
                        Clear all
                    </button>

                {/if}

            </div>

            <!-- Bibliotheksstatistiken -->

            <div class="grid grid-cols-2 gap-4 mb-6">

                <div class="bg-zinc-900 border border-zinc-800 rounded-2xl p-4 sm:p-5">

                    <FolderOpen size={22} class="text-violet-400 mb-3" />

                    <p class="text-zinc-500 text-sm">
                        Total recordings
                    </p>

                    <p class="text-2xl sm:text-3xl font-semibold mt-1">
                        {recordings.length}
                    </p>

                </div>

                <div class="bg-zinc-900 border border-zinc-800 rounded-2xl p-4 sm:p-5">

                    <HardDrive size={22} class="text-violet-400 mb-3" />

                    <p class="text-zinc-500 text-sm">
                        Total storage
                    </p>

                    <p class="text-2xl sm:text-3xl font-semibold mt-1">
                        {formatSize(totalSize)}
                    </p>

                </div>

            </div>

            <!-- Gespeicherte Aufnahmen -->

            {#if recordings.length > 0}

                <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-5">

                    {#each recordings as item (item.id)}

                        <article class="bg-zinc-900 border border-zinc-800 rounded-2xl p-5 min-w-0">

                            <!-- Aufnahmeinformationen -->

                            <div class="flex items-start gap-3 mb-5">

                                <div class="bg-violet-500/10 text-violet-400 p-3 rounded-xl">

                                    {#if item.mode === 'video'}
                                        <Video size={22} />
                                    {:else}
                                        <Mic size={22} />
                                    {/if}

                                </div>

                                <div class="flex-1 min-w-0">

                                    <!-- Aufnahme umbenennen -->

                                    {#if editingId === item.id}

                                        <div class="flex items-center gap-2">

                                            <input
                                                bind:value={newName}
                                                aria-label="Recording name"
                                                class="w-full min-w-0 bg-zinc-950 border border-zinc-700 rounded-lg px-2 py-1 text-sm"
                                            />

                                            <button
                                                onclick={() => saveRename(item)}
                                                aria-label="Save name"
                                                class="text-emerald-400"
                                            >
                                                <Check size={18} />
                                            </button>

                                            <button
                                                onclick={() => editingId = null}
                                                aria-label="Cancel rename"
                                                class="text-zinc-500"
                                            >
                                                <X size={18} />
                                            </button>

                                        </div>

                                    {:else}

                                        <div class="flex items-center gap-2">

                                            <p class="font-medium truncate">
                                                {item.name}
                                            </p>

                                            <button
                                                onclick={() => startRename(item)}
                                                aria-label="Rename recording"
                                                title="Rename recording"
                                                class="text-zinc-500 hover:text-violet-400"
                                            >
                                                <Pencil size={15} />
                                            </button>

                                        </div>

                                    {/if}

                                    <!-- Dateiformat und Größe -->

                                    <p class="text-zinc-500 text-xs mt-2">
                                        {item.format} · {formatSize(item.size)}
                                    </p>

                                    <!-- Aufnahmedauer -->

                                    <div class="flex items-center gap-1.5 text-zinc-500 text-xs mt-1">

                                        <Clock size={12} />

                                        {formatTime(item.duration)}

                                    </div>

                                    <!-- Videoauflösung -->

                                    {#if item.mode === 'video'}

                                        <div class="flex items-center gap-1.5 text-zinc-500 text-xs mt-1">

                                            <Monitor size={12} />

                                            {item.resolution}

                                            {#if item.fps}
                                                · {item.fps} FPS
                                            {/if}

                                        </div>

                                    {/if}

                                    <!-- Erstellungsdatum -->

                                    <p class="text-zinc-500 text-xs mt-1">
                                        {item.date.toLocaleString()}
                                    </p>

                                </div>

                            </div>

                            <!-- Aufnahme abspielen -->

                            {#if item.mode === 'video'}

                                <video
                                    src={item.url}
                                    controls
                                    preload="metadata"
                                    class="w-full aspect-video bg-black rounded-xl"
                                ></video>

                            {:else}

                                <div class="aspect-video bg-zinc-950 rounded-xl flex flex-col items-center justify-center gap-4 p-3">

                                    <AudioLines
                                        size={38}
                                        class="text-violet-400"
                                    />

                                    <audio
                                        src={item.url}
                                        controls
                                        preload="metadata"
                                        class="w-full"
                                    ></audio>

                                </div>

                            {/if}

                            <!-- Download und Löschen -->

                            <div class="flex gap-3 mt-5">

                                <a
                                    href={item.url}
                                    download={`${item.name}.${item.format.toLowerCase()}`}
                                    class="flex-1 bg-violet-600 hover:bg-violet-500 rounded-xl py-3 flex items-center justify-center gap-2 transition text-sm"
                                >
                                    <Download size={17} />
                                    Download
                                </a>

                                <button
                                    onclick={() => deleteRecording(item)}
                                    aria-label="Delete recording"
                                    title="Delete recording"
                                    class="bg-zinc-800 hover:bg-red-500/20 hover:text-red-400 rounded-xl px-4 transition"
                                >
                                    <Trash2 size={18} />
                                </button>

                            </div>

                        </article>

                    {/each}

                </div>

            {:else}

                <!-- Leere Aufnahmebibliothek -->

                <div class="border border-dashed border-zinc-800 rounded-2xl py-14 flex flex-col items-center gap-3">

                    <div class="bg-zinc-900 p-4 rounded-full text-zinc-500">
                        <FolderOpen size={30} />
                    </div>

                    <p class="font-medium">
                        No recordings yet
                    </p>

                    <p class="text-zinc-500 text-sm text-center px-4">
                        Your recordings will appear here.
                    </p>

                </div>

            {/if}

        </section>

        <!-- Footer -->

        <footer class="border-t border-zinc-800 mt-12 py-6 flex flex-wrap justify-between gap-3 text-xs text-zinc-500">

            <span>© 2026 Media Studio</span>

            <span>
                Built with SvelteKit, MediaRecorder & Web Audio API
            </span>

        </footer>

    </main>

</div>
