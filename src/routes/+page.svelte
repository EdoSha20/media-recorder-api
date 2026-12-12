<script>
    import { onMount, onDestroy, tick } from 'svelte';
    import AudioVisualizer from '#lib/AudioVisualizer.svelte';

    import {
        AudioLines, Video, VideoOff, Mic, MicOff,
        ShieldCheck, Circle, Square, Download,
        FolderOpen, AlertCircle, Trash2, Pause,
        Play, Pencil, Check, X, HardDrive,
        Settings, Monitor, RefreshCw, Power,
        FileAudio, FileVideo, Headphones
    } from 'lucide-svelte';

    // Kamera und Mikrofon

    /** @type {HTMLVideoElement | undefined} */
    let video = $state();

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
    let selectedId = $state(null);

    /** @type {string | null} */
    let editingId = $state(null);

    let newName = $state('');

    let selectedRecording = $derived(
        recordings.find(item => item.id === selectedId)
    );

    let totalSize = $derived(
        recordings.reduce((sum, item) => sum + item.size, 0)
    );

    let workspace = $state('live');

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

    let settingsLocked = $derived(
        !!stream || starting || recording || processing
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

    // Live-Kamera mit dem Videoelement verbinden

    $effect(() => {
        if (video) {
            video.srcObject = stream;
        }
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
        workspace = 'live';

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

            await tick();

            if (destroyed) return;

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

    // Aufnahmemodus wechseln

    /** @param {string} newMode */
    function changeMode(newMode) {
        if (settingsLocked) return;

        mode = newMode;
        workspace = 'live';
        seconds = 0;
        error = '';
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
            workspace = 'live';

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

// Timer zurücksetzen
seconds = 0;
elapsed = 0;

                selectedId = item.id;
                workspace = 'playback';

                // Geräte nach der Aufnahme freigeben
                stopMedia();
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

    // Aufnahme zur Wiedergabe auswählen

    /** @param {Recording} item */
    function selectRecording(item) {
        if (recording || processing || starting) return;

        stopMedia();

        selectedId = item.id;
        workspace = 'playback';
    }

    // Zum Live-Arbeitsbereich wechseln

    function openLiveWorkspace() {
        workspace = 'live';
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

        if (selectedId === item.id) {
            selectedId = recordings[0]?.id ?? null;

            if (!selectedId) {
                workspace = 'live';
            }
        }
    }

    // Alle Aufnahmen löschen

    function clearRecordings() {
        recordings.forEach(item => {
            URL.revokeObjectURL(item.url);
        });

        recordings = [];
        editingId = null;
        selectedId = null;
        workspace = 'live';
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
        content="Professional audio and video recording workspace."
    />

    <meta name="theme-color" content="#191b1c" />
</svelte:head>

<div class="studio">

    <!-- Hauptnavigation -->

    <header class="titlebar">

        <div class="brand">

            <div class="brand-icon">
                <AudioLines size={23} strokeWidth={1.8} />
            </div>

            <div>
                <h1>Media<span>Studio</span></h1>
                <p>RECORDING WORKSPACE</p>
            </div>

        </div>

        <div class="titlebar-center">
            <span class="project-dot"></span>
            Untitled session
        </div>

        <div class="privacy">
            <ShieldCheck size={15} />
            <span>Local session</span>
        </div>

    </header>

    <!-- Werkzeugleiste -->

    <nav class="toolbar" aria-label="Studio toolbar">

        <div class="mode-switch">

            <button
                class:active={mode === 'video'}
                onclick={() => changeMode('video')}
                disabled={settingsLocked}
                aria-pressed={mode === 'video'}
            >
                <Video size={16} />
                Video
            </button>

            <button
                class:active={mode === 'audio'}
                onclick={() => changeMode('audio')}
                disabled={settingsLocked}
                aria-pressed={mode === 'audio'}
            >
                <AudioLines size={17} />
                Audio
            </button>

        </div>

        <div class="toolbar-divider"></div>

        <button
            class="device-button"
            class:enabled={!!stream}
            onclick={() => stream ? stopMedia() : startMedia()}
            disabled={recording || starting || processing}
        >
            <Power size={15} />

            {starting
                ? 'Connecting...'
                : stream
                    ? 'Disable input'
                    : 'Enable input'}
        </button>

        <div class="toolbar-spacer"></div>

        <div class="status" aria-live="polite">

            <span
                class="status-dot"
                class:ready={!!stream && !recording}
                class:rec={recording && !paused}
                class:hold={paused}
                class:busy={processing || starting}
            ></span>

            {status}

        </div>

    </nav>

    <!-- Hauptarbeitsbereich -->

    <main class="workspace">

        <!-- Linker Dateibrowser -->

        <aside class="files-panel">

            <div class="panel-heading">

                <div>
                    <FolderOpen size={15} />
                    <h2>Files</h2>
                </div>

                <span class="file-count">
                    {recordings.length}
                </span>

            </div>

            <div class="file-table-heading">
                <span>Name</span>
                <span>Duration</span>
            </div>

            <div class="file-list">

                {#each recordings as item (item.id)}

                    <div
                        class="file-entry"
                        class:selected={selectedId === item.id && workspace === 'playback'}
                    >

                        <button
                            class="file-main"
                            onclick={() => selectRecording(item)}
                            disabled={recording || processing || starting}
                        >

                            <div class="file-icon">

                                {#if item.mode === 'video'}
                                    <FileVideo size={19} />
                                {:else}
                                    <FileAudio size={19} />
                                {/if}

                            </div>

                            <div class="file-text">

                                <span class="file-name">
                                    {item.name}
                                </span>

                                <span class="file-meta">
                                    {item.format} · {formatSize(item.size)}
                                </span>

                            </div>

                            <span class="file-duration">
                                {formatTime(item.duration).slice(3)}
                            </span>

                        </button>

                        {#if editingId === item.id}

                            <div class="rename-row">

                                <input
                                    bind:value={newName}
                                    aria-label="Recording name"
                                    onkeydown={(event) => {
                                        if (event.key === 'Enter') {
                                            saveRename(item);
                                        }

                                        if (event.key === 'Escape') {
                                            editingId = null;
                                        }
                                    }}
                                />

                                <button
                                    onclick={() => saveRename(item)}
                                    aria-label="Save name"
                                    title="Save name"
                                >
                                    <Check size={15} />
                                </button>

                                <button
                                    onclick={() => editingId = null}
                                    aria-label="Cancel rename"
                                    title="Cancel rename"
                                >
                                    <X size={15} />
                                </button>

                            </div>

                        {:else}

                            <div class="file-actions">

                                <button
                                    onclick={() => startRename(item)}
                                    aria-label="Rename recording"
                                    title="Rename"
                                >
                                    <Pencil size={13} />
                                </button>

                                <a
                                    href={item.url}
                                    download={`${item.name}.${item.format.toLowerCase()}`}
                                    aria-label="Download recording"
                                    title="Download"
                                >
                                    <Download size={14} />
                                </a>

                                <button
                                    class="delete-button"
                                    onclick={() => deleteRecording(item)}
                                    aria-label="Delete recording"
                                    title="Delete"
                                >
                                    <Trash2 size={14} />
                                </button>

                            </div>

                        {/if}

                    </div>

                {:else}

                    <div class="empty-files">

                        <FolderOpen size={34} strokeWidth={1} />

                        <p>No files in session</p>

                        <span>
                            Your recordings will appear here.
                        </span>

                    </div>

                {/each}

            </div>

            <div class="files-bottom">

                <div class="storage-info">

                    <HardDrive size={14} />

                    <span>Session storage</span>

                    <strong>{formatSize(totalSize)}</strong>

                </div>

                <button
                    class="clear-button"
                    onclick={confirmClear}
                    disabled={recordings.length === 0}
                >
                    <Trash2 size={14} />
                    Clear session
                </button>

            </div>

        </aside>

        <!-- Zentraler Aufnahmebereich -->

        <section class="editor">

            <!-- Editor-Tabs -->

            <div class="editor-tabs">

                <button
                    class:current={workspace === 'live'}
                    onclick={openLiveWorkspace}
                >
                    <Circle size={12} />
                    Live input
                </button>

                {#if selectedRecording}

                    <button
                        class:current={workspace === 'playback'}
                        onclick={() => {
                            if (selectedRecording) {
                                selectRecording(selectedRecording);
                            }
                        }}
                        disabled={recording || processing || starting}
                    >
                        <Play size={13} />

                        <span class="tab-name">
                            {selectedRecording.name}
                        </span>
                    </button>

                {/if}

            </div>

            <!-- Editor-Information -->

            <div class="editor-heading">

                <div class="editor-label">

                    {#if workspace === 'playback' && selectedRecording}

                        <Headphones size={15} />

                        <span>Recording playback</span>

                    {:else if mode === 'video'}

                        <Video size={15} />

                        <span>Camera monitor</span>

                    {:else}

                        <AudioLines size={16} />

                        <span>Waveform monitor</span>

                    {/if}

                </div>

                <span class="editor-format">

                    {#if workspace === 'playback' && selectedRecording}
                        {selectedRecording.format}
                    {:else if mode === 'video'}
                        {resolution || `${quality}p`}
                    {:else}
                        LIVE AUDIO
                    {/if}

                </span>

            </div>

            <!-- Vorschau und Wellenform -->

            <div class="monitor">

                {#if workspace === 'playback' && selectedRecording}

                    {#key selectedRecording.id}

                        {#if selectedRecording.mode === 'video'}

                            <!-- svelte-ignore a11y_media_has_caption -->
                            <video
                                class="playback-video"
                                src={selectedRecording.url}
                                controls
                                preload="metadata"
                            ></video>

                        {:else}

                            <div class="audio-playback">

                                <div class="audio-file-symbol">
                                    <AudioLines
                                        size={76}
                                        strokeWidth={1}
                                    />
                                </div>

                                <h2>{selectedRecording.name}</h2>

                                <p>
                                    {selectedRecording.format}
                                    ·
                                    {formatSize(selectedRecording.size)}
                                </p>

                                <audio
                                    src={selectedRecording.url}
                                    controls
                                    preload="metadata"
                                ></audio>

                            </div>

                        {/if}

                    {/key}

                {:else}

                    {#if mode === 'video'}

                        <!-- svelte-ignore a11y_media_has_caption -->
                        <video
                            bind:this={video}
                            class="live-video"
                            autoplay
                            muted
                            playsinline
                        ></video>

                    {/if}

                    {#if stream && mode === 'audio'}

                        <div class="live-audio">

                            <AudioVisualizer {stream} />

                        </div>

                    {:else if !stream}

                        <div class="monitor-grid"></div>

                        <div class="monitor-crosshair"></div>

                        <div class="standby-content">

                            <div class="standby-icon">

                                {#if mode === 'video'}
                                    <VideoOff size={37} strokeWidth={1.2} />
                                {:else}
                                    <MicOff size={37} strokeWidth={1.2} />
                                {/if}

                            </div>

                            <h2>
                                {starting
                                    ? 'Connecting to input'
                                    : 'No input signal'}
                            </h2>

                            <p>
                                {mode === 'video'
                                    ? 'Enable your camera and microphone.'
                                    : 'Enable your microphone to monitor audio.'}
                            </p>

                            <button
                                class="enable-button"
                                onclick={startMedia}
                                disabled={starting || processing}
                            >
                                <Power size={15} />

                                {starting
                                    ? 'Connecting...'
                                    : 'Enable input'}
                            </button>

                        </div>

                    {/if}

                    {#if recording && !processing}

                        <div class="recording-indicator" class:paused>

                            {#if paused}

                                <Pause size={12} fill="currentColor" />
                                PAUSED

                            {:else}

                                <span></span>
                                REC

                            {/if}

                        </div>

                    {/if}

                    {#if stream && mode === 'video'}

                        <div class="resolution-indicator">
                            {resolution}

                            {#if fps}
                                · {fps} FPS
                            {/if}
                        </div>

                    {/if}

                {/if}

            </div>

            <!-- Monitor-Status -->

            <div class="monitor-footer">

                <span>
                    {workspace === 'playback'
                        ? 'PLAYBACK'
                        : stream
                            ? 'LIVE INPUT'
                            : 'INPUT OFFLINE'}
                </span>

                <span>
                    {workspace === 'playback' && selectedRecording
                        ? formatTime(selectedRecording.duration)
                        : mode === 'video'
                            ? `${fps || 0} FPS`
                            : 'REAL-TIME SIGNAL'}
                </span>

            </div>

            <!-- Aufnahmesteuerung -->

            <div class="transport">

                <div class="time-display">

                    <span>RECORDING TIME</span>

                    <div
                        class="timecode"
                        class:recording-time={recording && !paused}
                        class:paused-time={paused}
                    >
                        {formatTime(seconds)}
                    </div>

                </div>

                <div class="transport-controls">

                    <!-- Gerät ein- und ausschalten -->

                    <button
                        class="transport-button"
                        class:input-active={!!stream}
                        onclick={() => stream ? stopMedia() : startMedia()}
                        disabled={recording || starting || processing}
                        aria-label={stream ? 'Disable input' : 'Enable input'}
                        title={stream ? 'Disable input' : 'Enable input'}
                    >

                        {#if mode === 'video'}

                            {#if stream}
                                <Video size={20} />
                            {:else}
                                <VideoOff size={20} />
                            {/if}

                        {:else}

                            {#if stream}
                                <Mic size={20} />
                            {:else}
                                <MicOff size={20} />
                            {/if}

                        {/if}

                    </button>

                    <!-- Aufnahme stoppen -->

                    <button
                        class="transport-button"
                        onclick={stopRecording}
                        disabled={!recording || processing}
                        aria-label="Stop recording"
                        title="Stop recording"
                    >
                        <Square size={17} fill="currentColor" />
                    </button>

                    <!-- Aufnahme pausieren -->

                    <button
                        class="transport-button"
                        class:pause-active={paused}
                        onclick={togglePause}
                        disabled={!recording || processing}
                        aria-label={paused ? 'Resume recording' : 'Pause recording'}
                        title={paused ? 'Resume recording' : 'Pause recording'}
                    >

                        {#if paused}
                            <Play size={19} fill="currentColor" />
                        {:else}
                            <Pause size={19} fill="currentColor" />
                        {/if}

                    </button>

                    <!-- Aufnahme starten -->

                    <button
                        class="record-button"
                        onclick={startRecording}
                        disabled={!stream || recording || processing}
                        aria-label="Start recording"
                        title="Start recording"
                    >
                        <span></span>
                    </button>

                </div>

                <div class="transport-description">

                    <span>TRANSPORT</span>

                    <p>
                        {processing
                            ? 'Saving recording...'
                            : paused
                                ? 'Recording paused'
                                : recording
                                    ? 'Recording in progress'
                                    : 'Ready for capture'}
                    </p>

                </div>

            </div>

            {#if error}

                <div class="error-message" role="alert">

                    <AlertCircle size={18} />

                    <span>{error}</span>

                    <button
                        onclick={() => error = ''}
                        aria-label="Dismiss error"
                    >
                        <X size={16} />
                    </button>

                </div>

            {/if}

            <!-- Unterer Editorbereich -->

            <div class="session-strip">

                <div>
                    <span>SESSION</span>
                    <strong>Untitled session</strong>
                </div>

                <div>
                    <span>MODE</span>
                    <strong>{mode === 'video' ? 'Video' : 'Audio'}</strong>
                </div>

                <div>
                    <span>FORMAT</span>
                    <strong>Automatic</strong>
                </div>

                <div>
                    <span>FILES</span>
                    <strong>{recordings.length}</strong>
                </div>

            </div>

        </section>

        <!-- Rechtes Properties-Panel -->

        <aside class="properties-panel">

            <div class="panel-heading">

                <div>
                    <Settings size={15} />
                    <h2>Properties</h2>
                </div>

            </div>

            <!-- Eingabegeräte -->

            <section class="property-section">

                <div class="property-heading">

                    <h3>Input devices</h3>

                    <button
                        class="icon-button"
                        onclick={refreshDevices}
                        disabled={refreshing || starting}
                        aria-label="Refresh devices"
                        title="Refresh devices"
                    >
                        <RefreshCw
                            size={14}
                            class={refreshing ? 'spinning' : ''}
                        />
                    </button>

                </div>

                {#if mode === 'video'}

                    <label class="field">

                        <span>
                            <Video size={13} />
                            Camera
                        </span>

                        <select
                            bind:value={cameraId}
                            disabled={settingsLocked}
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

                <label class="field">

                    <span>
                        <Mic size={13} />
                        Microphone
                    </span>

                    <select
                        bind:value={microphoneId}
                        disabled={settingsLocked}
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

                <p class="property-note">
                    {stream
                        ? 'Disable input to change devices.'
                        : 'Device names appear after granting permission.'}
                </p>

                {#if deviceError}

                    <p class="device-error" role="alert">
                        {deviceError}
                    </p>

                {/if}

            </section>

            <!-- Videoqualität -->

            {#if mode === 'video'}

                <section class="property-section">

                    <div class="property-heading">
                        <h3>Video settings</h3>
                        <Monitor size={14} />
                    </div>

                    <span class="field-caption">
                        Capture resolution
                    </span>

                    <div class="quality-options">

                        {#each qualities as item}

                            <button
                                class="quality-option"
                                class:chosen={quality === item.height}
                                onclick={() => quality = item.height}
                                disabled={settingsLocked}
                                aria-pressed={quality === item.height}
                            >

                                <span class="radio-indicator"></span>

                                <div>

                                    <strong>
                                        {item.height}p
                                        <span>{item.name}</span>
                                    </strong>

                                    <small>
                                        {item.width} × {item.height}
                                    </small>

                                </div>

                                {#if quality === item.height}
                                    <Check size={14} />
                                {/if}

                            </button>

                        {/each}

                    </div>

                    <p class="property-note">
                        Actual resolution depends on your camera.
                    </p>

                </section>

            {:else}

                <!-- Audioeinstellungen -->

                <section class="property-section">

                    <div class="property-heading">
                        <h3>Audio settings</h3>
                        <AudioLines size={15} />
                    </div>

                    <div class="info-row">
                        <span>Visualization</span>
                        <strong>Waveform</strong>
                    </div>

                    <div class="info-row">
                        <span>Input meter</span>
                        <strong>40 segments</strong>
                    </div>

                    <div class="info-row">
                        <span>Monitoring</span>
                        <strong class:green={!!stream}>
                            {stream ? 'Active' : 'Inactive'}
                        </strong>
                    </div>

                    <p class="property-note">
                        Real-time microphone analysis using the Web Audio API.
                    </p>

                </section>

            {/if}

            <!-- Aktueller Gerätestatus -->

            <section class="property-section">

                <div class="property-heading">
                    <h3>Signal information</h3>
                    <AudioLines size={14} />
                </div>

                <div class="info-row">
                    <span>Camera</span>

                    <strong class:green={!!stream && mode === 'video'}>
                        {stream && mode === 'video'
                            ? 'Active'
                            : 'Inactive'}
                    </strong>
                </div>

                <div class="info-row">
                    <span>Microphone</span>

                    <strong class:green={!!stream}>
                        {stream ? 'Active' : 'Inactive'}
                    </strong>
                </div>

                {#if mode === 'video'}

                    <div class="info-row">
                        <span>Resolution</span>
                        <strong>{resolution || '—'}</strong>
                    </div>

                    <div class="info-row">
                        <span>Frame rate</span>
                        <strong>{fps ? `${fps} FPS` : '—'}</strong>
                    </div>

                {/if}

                <div class="info-row">
                    <span>Encoder</span>
                    <strong>MediaRecorder</strong>
                </div>

            </section>

            <!-- Informationen zur ausgewählten Datei -->

            {#if selectedRecording}

                <section class="property-section">

                    <div class="property-heading">
                        <h3>File information</h3>
                    </div>

                    <div class="selected-file-name">
                        {selectedRecording.name}
                    </div>

                    <div class="info-row">
                        <span>Format</span>
                        <strong>{selectedRecording.format}</strong>
                    </div>

                    <div class="info-row">
                        <span>Size</span>
                        <strong>{formatSize(selectedRecording.size)}</strong>
                    </div>

                    <div class="info-row">
                        <span>Duration</span>
                        <strong>{formatTime(selectedRecording.duration)}</strong>
                    </div>

                    {#if selectedRecording.mode === 'video'}

                        <div class="info-row">
                            <span>Resolution</span>
                            <strong>{selectedRecording.resolution}</strong>
                        </div>

                        <div class="info-row">
                            <span>Frame rate</span>
                            <strong>
                                {selectedRecording.fps || '—'} FPS
                            </strong>
                        </div>

                    {/if}

                    <p class="property-note">
                        {selectedRecording.date.toLocaleString()}
                    </p>

                    <a
                        class="export-button"
                        href={selectedRecording.url}
                        download={`${selectedRecording.name}.${selectedRecording.format.toLowerCase()}`}
                    >
                        <Download size={15} />
                        Export recording
                    </a>

                </section>

            {/if}

            <!-- Datenschutz -->

            <div class="privacy-note">

                <ShieldCheck size={18} />

                <div>
                    <strong>Private workspace</strong>

                    <p>
                        Recordings stay in your browser.
                        Export your files before closing this page.
                    </p>
                </div>

            </div>

        </aside>

    </main>

    <!-- Statusleiste -->

    <footer class="statusbar">

        <div class="statusbar-left">

            <span class="connection-dot"></span>

            <span>Local workspace</span>

            <span class="footer-divider"></span>

            <span>MediaRecorder API</span>

        </div>

        <div class="statusbar-right">

            <span>{recordings.length} files</span>

            <span class="footer-divider"></span>

            <span>{formatSize(totalSize)}</span>

            <span class="footer-divider"></span>

            <span>Media Studio 1.0</span>

        </div>

    </footer>

</div>

<style>
    /* Grunddesign */

    :global(body) {
        margin: 0;
        background: #191b1c;
        color: #d5d8d9;
        font-family: Arial, Helvetica, sans-serif;
        color-scheme: dark;
    }

    .studio {
        --background: #191b1c;
        --panel: #242627;
        --surface: #2c2e30;
        --border: #383b3d;
        --muted: #92999c;
        --accent: #5ed5bd;
        --red: #e34d55;

        min-height: 100dvh;
        display: flex;
        flex-direction: column;
        background: var(--background);
        font-size: 13px;
    }

    .studio * {
        box-sizing: border-box;
    }

    button,
    input,
    select,
    a {
        font: inherit;
    }

    button,
    a {
        transition:
            background 150ms,
            color 150ms,
            border-color 150ms;
    }

    button {
        cursor: pointer;
    }

    button:disabled {
        opacity: 0.4;
        cursor: not-allowed;
    }

    button:focus-visible,
    a:focus-visible,
    input:focus-visible,
    select:focus-visible {
        outline: 2px solid var(--accent);
        outline-offset: 2px;
    }

    /* Hauptnavigation */

    .titlebar {
        height: 65px;
        padding: 0 22px;
        display: flex;
        align-items: center;
        justify-content: space-between;
        gap: 16px;
        background: #202223;
        border-bottom: 1px solid var(--border);
    }

    .brand {
        display: flex;
        align-items: center;
        gap: 12px;
    }

    .brand-icon {
        width: 38px;
        height: 38px;
        display: grid;
        place-items: center;
        color: var(--accent);
        background: #172d28;
        border: 1px solid #34584f;
        border-radius: 6px;
    }

    .brand h1 {
        margin: 0;
        font-size: 20px;
        font-weight: 600;
        letter-spacing: -0.7px;
        color: #f0f2f2;
    }

    .brand h1 span {
        color: var(--accent);
    }

    .brand p {
        margin: 4px 0 0;
        font-size: 8px;
        letter-spacing: 1.8px;
        color: var(--muted);
    }

    .titlebar-center {
        display: flex;
        align-items: center;
        gap: 8px;
        color: var(--muted);
        font-size: 12px;
    }

    .project-dot {
        width: 6px;
        height: 6px;
        background: #8d9598;
        border-radius: 50%;
    }

    .privacy {
        display: flex;
        align-items: center;
        gap: 7px;
        color: var(--accent);
        font-size: 11px;
    }

    /* Werkzeugleiste */

    .toolbar {
        min-height: 49px;
        display: flex;
        align-items: center;
        gap: 14px;
        padding: 7px 15px;
        background: var(--panel);
        border-bottom: 1px solid #101112;
    }

    .mode-switch {
        display: flex;
        gap: 3px;
        padding: 3px;
        background: #191b1c;
        border: 1px solid #35383a;
        border-radius: 4px;
    }

    .mode-switch button {
        display: flex;
        align-items: center;
        gap: 8px;
        padding: 7px 17px;
        border: 1px solid transparent;
        background: transparent;
        color: #a5abad;
        border-radius: 2px;
        font-size: 12px;
    }

    .mode-switch button.active {
        color: var(--accent);
        background: #303b39;
        border-color: #41544f;
    }

    .mode-switch button.active:disabled {
        opacity: 0.85;
    }

    .mode-switch button:hover:not(:disabled) {
        background: #35393b;
    }

    .toolbar-divider {
        height: 25px;
        width: 1px;
        background: var(--border);
    }

    .device-button {
        display: flex;
        align-items: center;
        gap: 7px;
        padding: 8px 12px;
        border: 1px solid #44484a;
        background: #303234;
        color: #c8cdcf;
        border-radius: 3px;
        font-size: 11px;
    }

    .device-button:hover:not(:disabled) {
        background: #3b4042;
    }

    .device-button.enabled {
        color: var(--accent);
        border-color: #45665d;
    }

    .toolbar-spacer {
        flex: 1;
    }

    .status {
        display: flex;
        align-items: center;
        gap: 8px;
        font-size: 12px;
        color: #b8bfc1;
    }

    .status-dot {
        width: 7px;
        height: 7px;
        border-radius: 50%;
        background: #747b7e;
    }

    .status-dot.ready {
        background: var(--accent);
    }

    .status-dot.rec {
        background: var(--red);
        animation: blink 1.4s infinite;
    }

    .status-dot.hold {
        background: #d6b45c;
    }

    .status-dot.busy {
        background: #76a9e4;
    }

    /* Hauptlayout */

    .workspace {
        display: grid;
        grid-template-columns: 245px minmax(0, 1fr) 265px;
        flex: 1;
        min-height: calc(100dvh - 143px);
    }

    .files-panel,
    .properties-panel {
        display: flex;
        flex-direction: column;
        min-width: 0;
        background: var(--panel);
    }

    .files-panel {
        border-right: 1px solid #101112;
    }

    .properties-panel {
        border-left: 1px solid #101112;
    }

    .panel-heading {
        min-height: 42px;
        display: flex;
        align-items: center;
        justify-content: space-between;
        padding: 0 14px;
        background: #2c2e30;
        border-bottom: 1px solid #151718;
    }

    .panel-heading > div {
        display: flex;
        align-items: center;
        gap: 8px;
        color: #a9b1b3;
    }

    .panel-heading h2 {
        margin: 0;
        font-size: 12px;
        font-weight: 600;
        color: #e0e3e4;
    }

    .file-count {
        font-family: monospace;
        font-size: 11px;
        color: var(--muted);
    }

    /* Dateibrowser */

    .file-table-heading {
        display: flex;
        justify-content: space-between;
        padding: 10px 13px;
        color: #8b9396;
        background: #202223;
        border-bottom: 1px solid var(--border);
        font-size: 10px;
    }

    .file-list {
        flex: 1;
        overflow-y: auto;
        min-height: 180px;
    }

    .file-entry {
        border-bottom: 1px solid #333638;
        border-left: 2px solid transparent;
    }

    .file-entry.selected {
        background: #303b39;
        border-left-color: var(--accent);
    }

    .file-main {
        display: flex;
        align-items: center;
        gap: 8px;
        width: 100%;
        padding: 13px 10px;
        border: 0;
        background: transparent;
        text-align: left;
        color: #d5d9da;
    }

    .file-main:hover:not(:disabled) {
        background: #303537;
    }

    .file-icon {
        color: var(--accent);
        flex-shrink: 0;
    }

    .file-text {
        display: flex;
        flex-direction: column;
        gap: 5px;
        flex: 1;
        min-width: 0;
    }

    .file-name {
        font-size: 11px;
        overflow: hidden;
        white-space: nowrap;
        text-overflow: ellipsis;
    }

    .file-meta {
        font-size: 9px;
        color: var(--muted);
    }

    .file-duration {
        font-family: monospace;
        font-size: 10px;
        color: #a4abad;
    }

    .file-actions {
        display: flex;
        justify-content: flex-end;
        gap: 3px;
        padding: 0 10px 8px;
    }

    .file-actions button,
    .file-actions a,
    .rename-row button {
        display: grid;
        place-items: center;
        width: 26px;
        height: 25px;
        border: 0;
        background: transparent;
        color: #a2aaad;
        border-radius: 3px;
    }

    .file-actions button:hover,
    .file-actions a:hover,
    .rename-row button:hover {
        background: #414749;
        color: var(--accent);
    }

    .file-actions .delete-button:hover {
        color: var(--red);
    }

    .rename-row {
        display: flex;
        align-items: center;
        gap: 3px;
        padding: 0 10px 10px;
    }

    .rename-row input {
        width: 100%;
        min-width: 0;
        padding: 6px;
        background: #181a1b;
        color: #e2e5e6;
        border: 1px solid #4a5552;
        border-radius: 2px;
        font-size: 11px;
    }

    .empty-files {
        display: flex;
        flex-direction: column;
        align-items: center;
        gap: 9px;
        padding: 55px 20px;
        text-align: center;
        color: #6e777a;
    }

    .empty-files p {
        margin: 4px 0 0;
        font-size: 12px;
        color: #b2b9bb;
    }

    .empty-files span {
        font-size: 11px;
        line-height: 1.6;
    }

    .files-bottom {
        padding: 13px;
        border-top: 1px solid var(--border);
    }

    .storage-info {
        display: flex;
        align-items: center;
        gap: 6px;
        font-size: 10px;
        color: var(--muted);
    }

    .storage-info strong {
        margin-left: auto;
        color: #d3d8d9;
        font-weight: 400;
        font-family: monospace;
    }

    .clear-button {
        display: flex;
        align-items: center;
        justify-content: center;
        gap: 7px;
        width: 100%;
        padding: 9px;
        margin-top: 14px;
        border: 1px solid #404446;
        border-radius: 3px;
        background: #2b2e30;
        color: #b6bec0;
        font-size: 11px;
    }

    .clear-button:hover:not(:disabled) {
        color: #f08489;
        background: #3b292c;
        border-color: #654044;
    }

    /* Zentraler Editor */

    .editor {
        display: flex;
        flex-direction: column;
        min-width: 0;
        background: #191b1c;
    }

    .editor-tabs {
        display: flex;
        min-height: 42px;
        background: #242627;
        border-bottom: 1px solid #101112;
        overflow-x: auto;
    }

    .editor-tabs button {
        display: flex;
        align-items: center;
        gap: 8px;
        min-width: 115px;
        max-width: 230px;
        padding: 0 17px;
        border: 0;
        border-right: 1px solid #161819;
        border-top: 2px solid transparent;
        background: #242627;
        color: #939b9e;
        font-size: 11px;
        white-space: nowrap;
    }

    .editor-tabs button.current {
        border-top-color: var(--accent);
        background: #191b1c;
        color: #e1e5e5;
    }

    .editor-tabs button:hover:not(:disabled) {
        color: var(--accent);
    }

    .tab-name {
        overflow: hidden;
        text-overflow: ellipsis;
    }

    .editor-heading {
        display: flex;
        align-items: center;
        justify-content: space-between;
        gap: 10px;
        min-height: 38px;
        padding: 0 15px;
        background: #202223;
        border-bottom: 1px solid var(--border);
    }

    .editor-label {
        display: flex;
        align-items: center;
        gap: 8px;
        font-size: 11px;
        color: #adb5b7;
    }

    .editor-format {
        color: #929b9d;
        font-family: monospace;
        font-size: 10px;
    }

    /* Kamera-Monitor */

    .monitor {
        position: relative;
        flex: 1;
        min-height: 380px;
        display: flex;
        align-items: center;
        justify-content: center;
        overflow: hidden;
        background: #101212;
    }

    .monitor-grid {
        position: absolute;
        inset: 0;
        background-image:
            linear-gradient(#ffffff04 1px, transparent 1px),
            linear-gradient(90deg, #ffffff04 1px, transparent 1px);
        background-size: 32px 32px;
        pointer-events: none;
    }

    .monitor-crosshair {
        position: absolute;
        inset: 0;
        pointer-events: none;
    }

    .monitor-crosshair::before,
    .monitor-crosshair::after {
        content: '';
        position: absolute;
        background: #ffffff08;
    }

    .monitor-crosshair::before {
        left: 50%;
        top: 0;
        bottom: 0;
        width: 1px;
    }

    .monitor-crosshair::after {
        top: 50%;
        left: 0;
        right: 0;
        height: 1px;
    }

    .live-video,
    .playback-video {
        position: absolute;
        inset: 0;
        width: 100%;
        height: 100%;
        object-fit: contain;
        background: #101212;
    }

    .standby-content {
        position: relative;
        z-index: 1;
        display: flex;
        flex-direction: column;
        align-items: center;
        padding: 25px;
        text-align: center;
    }

    .standby-icon {
        display: grid;
        place-items: center;
        width: 77px;
        height: 77px;
        margin-bottom: 21px;
        border: 1px solid #353c3b;
        background: #1c2221;
        color: #738581;
        border-radius: 5px;
    }

    .standby-content h2 {
        margin: 0;
        font-size: 18px;
        font-weight: 500;
        color: #d0d6d6;
        letter-spacing: -0.4px;
    }

    .standby-content p {
        margin: 10px 0 24px;
        color: #788284;
        font-size: 12px;
        line-height: 1.6;
    }

    .enable-button {
        display: flex;
        align-items: center;
        gap: 9px;
        padding: 10px 19px;
        border: 1px solid #43685e;
        border-radius: 3px;
        background: #223c35;
        color: var(--accent);
        font-size: 12px;
    }

    .enable-button:hover:not(:disabled) {
        background: #315348;
        border-color: var(--accent);
    }

    .live-audio {
        width: 100%;
        min-width: 0;
    }

    .recording-indicator {
        position: absolute;
        top: 15px;
        right: 15px;
        z-index: 2;
        display: flex;
        align-items: center;
        gap: 7px;
        padding: 7px 10px;
        background: #311b1d;
        color: #ff777e;
        border: 1px solid #7b393f;
        font-family: monospace;
        font-size: 11px;
        border-radius: 2px;
    }

    .recording-indicator span {
        width: 7px;
        height: 7px;
        background: var(--red);
        border-radius: 50%;
        animation: blink 1.4s infinite;
    }

    .recording-indicator.paused {
        color: #e1bc63;
        background: #332c1c;
        border-color: #6a5830;
    }

    .resolution-indicator {
        position: absolute;
        right: 15px;
        bottom: 15px;
        padding: 6px 9px;
        background: #111b;
        color: #d3d9da;
        font-family: monospace;
        font-size: 10px;
    }

    /* Audio-Wiedergabe */

    .audio-playback {
        width: 100%;
        padding: 35px;
        text-align: center;
    }

    .audio-file-symbol {
        display: grid;
        place-items: center;
        width: 120px;
        height: 120px;
        margin: 0 auto 25px;
        background: #172622;
        border: 1px solid #2c453d;
        color: var(--accent);
    }

    .audio-playback h2 {
        margin: 0;
        color: #e1e6e5;
        font-size: 18px;
        font-weight: 500;
        overflow-wrap: anywhere;
    }

    .audio-playback p {
        color: var(--muted);
        font-size: 12px;
        margin: 10px 0 25px;
    }

    .audio-playback audio {
        width: 100%;
        max-width: 420px;
    }

    .monitor-footer {
        display: flex;
        justify-content: space-between;
        padding: 9px 14px;
        background: #1d2021;
        border-top: 1px solid #333738;
        border-bottom: 1px solid #101112;
        color: #838d90;
        font-family: monospace;
        font-size: 9px;
        letter-spacing: 0.7px;
    }

    /* Transportleiste */

    .transport {
        display: flex;
        align-items: center;
        justify-content: space-between;
        flex-wrap: wrap;
        gap: 18px;
        padding: 22px 18px;
        background: #282b2c;
        border-bottom: 1px solid #101112;
    }

    .time-display > span,
    .transport-description > span {
        font-size: 9px;
        color: #879194;
        letter-spacing: 1.3px;
    }

    .timecode {
        margin-top: 6px;
        color: var(--accent);
        font-family: 'SF Mono', Consolas, monospace;
        font-size: clamp(22px, 2.3vw, 35px);
        font-weight: 400;
        font-variant-numeric: tabular-nums;
        letter-spacing: -1px;
    }

    .timecode.recording-time {
        color: #f46b72;
    }

    .timecode.paused-time {
        color: #d6b45c;
    }

    .transport-controls {
        display: flex;
        align-items: center;
        gap: 6px;
    }

    .transport-button {
        display: grid;
        place-items: center;
        width: 40px;
        height: 39px;
        border: 1px solid #484d4f;
        border-radius: 3px;
        background: #343739;
        color: #d0d5d7;
    }

    .transport-button:hover:not(:disabled) {
        background: #454b4d;
        border-color: #697274;
    }

    .transport-button.input-active {
        color: var(--accent);
        background: #2a4039;
        border-color: #48665d;
    }

    .transport-button.pause-active {
        color: #e1bc63;
        background: #423a28;
        border-color: #71613c;
    }

    .record-button {
        display: grid;
        place-items: center;
        width: 49px;
        height: 39px;
        background: #3a292c;
        border: 1px solid #764148;
        border-radius: 3px;
    }

    .record-button span {
        width: 19px;
        height: 19px;
        background: var(--red);
        border-radius: 50%;
    }

    .record-button:hover:not(:disabled) {
        background: #543036;
        border-color: #e34d55;
    }

    .transport-description {
        text-align: right;
    }

    .transport-description p {
        margin: 7px 0 0;
        font-size: 11px;
        color: #b7c0c2;
    }

    /* Session-Leiste */

    .session-strip {
        display: grid;
        grid-template-columns: 1.5fr 1fr 1fr 0.5fr;
        background: #202223;
        padding: 16px;
        gap: 15px;
        border-bottom: 1px solid var(--border);
    }

    .session-strip > div {
        display: flex;
        flex-direction: column;
        gap: 7px;
        min-width: 0;
    }

    .session-strip span {
        font-size: 9px;
        color: #7e888b;
        letter-spacing: 1px;
    }

    .session-strip strong {
        font-size: 11px;
        color: #c6cecf;
        font-weight: 400;
    }

    /* Properties */

    .property-section {
        padding: 16px 14px;
        border-bottom: 1px solid var(--border);
    }

    .property-heading {
        display: flex;
        align-items: center;
        justify-content: space-between;
        gap: 8px;
        margin-bottom: 17px;
        color: #899396;
    }

    .property-heading h3 {
        margin: 0;
        color: #d5dadb;
        font-size: 12px;
        font-weight: 600;
    }

    .icon-button {
        display: grid;
        place-items: center;
        width: 24px;
        height: 24px;
        padding: 0;
        border: 1px solid #424749;
        background: #2d3032;
        color: #9ba5a8;
        border-radius: 2px;
    }

    .icon-button:hover:not(:disabled) {
        color: var(--accent);
        background: #3a4241;
    }

    .field {
        display: block;
        margin-bottom: 15px;
    }

    .field > span {
        display: flex;
        align-items: center;
        gap: 7px;
        margin-bottom: 8px;
        color: #a4adaf;
        font-size: 11px;
    }

    .field select {
        width: 100%;
        min-width: 0;
        padding: 9px 7px;
        background: #191b1c;
        border: 1px solid #44494b;
        border-radius: 3px;
        color: #d2d8da;
        font-size: 11px;
    }

    .field select:disabled {
        opacity: 0.5;
    }

    .property-note {
        margin: 12px 0 0;
        font-size: 10px;
        line-height: 1.7;
        color: #8c9699;
    }

    .field-caption {
        display: block;
        margin-bottom: 10px;
        font-size: 10px;
        color: #9ca6a9;
    }

    /* Qualitätseinstellungen */

    .quality-options {
        display: flex;
        flex-direction: column;
        gap: 5px;
    }

    .quality-option {
        display: flex;
        align-items: center;
        gap: 9px;
        padding: 10px;
        border: 1px solid #3b4042;
        border-radius: 3px;
        background: #202223;
        color: #b9c1c3;
        text-align: left;
    }

    .quality-option > div {
        flex: 1;
    }

    .quality-option.chosen {
        background: #293a35;
        border-color: #45645b;
        color: var(--accent);
    }

    .quality-option.chosen:disabled {
        opacity: 0.8;
    }

    .quality-option:hover:not(:disabled) {
        border-color: #638b7e;
    }

    .quality-option strong {
        display: block;
        font-size: 11px;
        font-weight: 500;
    }

    .quality-option strong span {
        margin-left: 4px;
        font-size: 10px;
        color: #a1acad;
    }

    .quality-option small {
        display: block;
        margin-top: 5px;
        color: #859092;
        font-family: monospace;
        font-size: 10px;
    }

    .radio-indicator {
        width: 12px;
        height: 12px;
        border: 1px solid #687274;
        border-radius: 50%;
    }

    .chosen .radio-indicator {
        background: var(--accent);
        border: 3px solid #293a35;
        outline: 1px solid var(--accent);
    }

    /* Informationen */

    .info-row {
        display: flex;
        align-items: center;
        justify-content: space-between;
        gap: 8px;
        padding: 7px 0;
        font-size: 11px;
    }

    .info-row > span {
        color: #929c9e;
    }

    .info-row strong {
        font-size: 10px;
        font-weight: 400;
        color: #cbd2d4;
        text-align: right;
        overflow-wrap: anywhere;
    }

    .info-row strong.green {
        color: var(--accent);
    }

    .selected-file-name {
        margin-bottom: 10px;
        color: var(--accent);
        font-size: 12px;
        overflow-wrap: anywhere;
    }

    .export-button {
        display: flex;
        align-items: center;
        justify-content: center;
        gap: 8px;
        padding: 10px;
        margin-top: 15px;
        border: 1px solid #45685e;
        border-radius: 3px;
        background: #263e36;
        color: var(--accent);
        text-decoration: none;
        font-size: 11px;
    }

    .export-button:hover {
        background: #34554a;
    }

    /* Datenschutz */

    .privacy-note {
        display: flex;
        align-items: flex-start;
        gap: 10px;
        padding: 20px 14px;
        margin-top: auto;
        color: #7fa99c;
    }

    .privacy-note > :global(svg) {
        flex-shrink: 0;
    }

    .privacy-note strong {
        color: #a8c0b9;
        font-size: 11px;
        font-weight: 500;
    }

    .privacy-note p {
        margin: 6px 0 0;
        color: #879295;
        font-size: 10px;
        line-height: 1.7;
    }

    /* Fehlermeldungen */

    .error-message {
        display: flex;
        align-items: center;
        gap: 10px;
        padding: 13px;
        background: #382427;
        border-bottom: 1px solid #754147;
        color: #f38e94;
        font-size: 12px;
    }

    .error-message span {
        flex: 1;
    }

    .error-message button {
        background: transparent;
        border: 0;
        color: #f38e94;
    }

    .device-error {
        color: #f38e94;
        font-size: 11px;
    }

    /* Statusleiste */

    .statusbar {
        min-height: 29px;
        display: flex;
        align-items: center;
        justify-content: space-between;
        gap: 15px;
        padding: 6px 13px;
        background: #202223;
        border-top: 1px solid #101112;
        color: #929c9e;
        font-size: 10px;
    }

    .statusbar-left,
    .statusbar-right {
        display: flex;
        align-items: center;
        gap: 10px;
    }

    .connection-dot {
        width: 6px;
        height: 6px;
        border-radius: 50%;
        background: var(--accent);
    }

    .footer-divider {
        width: 1px;
        height: 11px;
        background: #44494b;
    }

    /* Animationen */

    @keyframes blink {
        50% {
            opacity: 0.35;
        }
    }

    @keyframes spin {
        to {
            transform: rotate(360deg);
        }
    }

    :global(.spinning) {
        animation: spin 1s linear infinite;
    }

    /* Responsive Design */

    @media (max-width: 1200px) {
        .workspace {
            grid-template-columns: 210px minmax(0, 1fr) 235px;
        }

        .transport-description {
            display: none;
        }

        .transport {
            justify-content: space-between;
        }
    }

    @media (max-width: 1000px) {
        .workspace {
            grid-template-columns: 210px minmax(0, 1fr);
        }

        .properties-panel {
            grid-column: 1 / -1;
            display: grid;
            grid-template-columns: repeat(3, minmax(0, 1fr));
            border-top: 1px solid #101112;
            border-left: 0;
        }

        .properties-panel > .panel-heading {
            grid-column: 1 / -1;
        }

        .property-section {
            border-right: 1px solid var(--border);
        }

        .monitor {
            min-height: 440px;
        }
    }

    @media (max-width: 700px) {
        .titlebar {
            height: 60px;
            padding: 0 12px;
        }

        .titlebar-center {
            display: none;
        }

        .privacy span {
            display: none;
        }

        .toolbar {
            gap: 7px;
            padding: 7px;
            flex-wrap: wrap;
        }

        .mode-switch button {
            padding: 7px 10px;
        }

        .toolbar-divider {
            display: none;
        }

        .workspace {
            display: flex;
            flex-direction: column;
        }

        .editor {
            order: 0;
        }

        .files-panel {
            order: 1;
            border-top: 1px solid #101112;
            border-right: 0;
        }

        .properties-panel {
            order: 2;
            grid-template-columns: 1fr;
        }

        .monitor {
            min-height: 300px;
        }

        .transport {
            flex-direction: column;
            justify-content: center;
            gap: 17px;
        }

        .time-display {
            text-align: center;
        }

        .timecode {
            font-size: 33px;
        }

        .transport-button {
            width: 47px;
            height: 43px;
        }

        .record-button {
            width: 56px;
            height: 43px;
        }

        .session-strip {
            grid-template-columns: 1fr 1fr;
        }

        .statusbar {
            flex-wrap: wrap;
            font-size: 9px;
        }

        .statusbar-left,
        .statusbar-right {
            gap: 6px;
        }

        .audio-playback {
            padding: 20px;
        }
    }

    @media (prefers-reduced-motion: reduce) {
        button,
        a {
            transition: none;
        }

        .status-dot.rec,
        .recording-indicator span {
            animation: none;
        }
    }

    /* =========================================
   PROFESSIONAL STUDIO – DESIGN IMPROVEMENTS
   ========================================= */

:global(html),
:global(body) {
    margin: 0;
    width: 100%;
    height: 100%;
    background: #191b1c;
}

/* Besserer Textkontrast */

.studio {
    --muted: #a4adaf;
}

.property-note,
.standby-content p,
.empty-files span,
.field-caption,
.session-strip span,
.monitor-footer,
.file-table-heading {
    color: #a4adaf;
}

/* Kompaktere Navigation */

.titlebar {
    height: 56px;
    min-height: 56px;
    padding: 0 18px;
    flex-shrink: 0;
}

.brand-icon {
    width: 34px;
    height: 34px;
}

.brand h1 {
    font-size: 19px;
}

.brand p {
    font-size: 8px;
    margin-top: 3px;
}

.toolbar {
    min-height: 44px;
    padding: 5px 12px;
    flex-shrink: 0;
}

.mode-switch button {
    padding: 6px 15px;
}

/* Kompaktere Panel-Überschriften */

.panel-heading,
.editor-tabs {
    min-height: 36px;
    flex-shrink: 0;
}

.editor-heading {
    min-height: 32px;
    flex-shrink: 0;
}

/* Kompaktere Einstellungen */

.property-section {
    padding: 13px;
}

.property-heading {
    margin-bottom: 12px;
}

.field {
    margin-bottom: 12px;
}

.field select {
    padding: 8px;
}

.quality-option {
    padding: 8px 10px;
}

.property-note {
    margin-top: 8px;
}

/* Verbesserte Aufnahmeleiste */

.transport {
    padding: 14px 18px;
    flex-shrink: 0;
    background: #282b2c;
    border-top: 1px solid #3b4042;
}

.timecode {
    font-size: 30px;
    letter-spacing: -1px;
}

.transport-controls {
    gap: 8px;
}

.transport-button {
    width: 43px;
    height: 40px;
}

.record-button {
    width: 54px;
    height: 40px;
}

.record-button span {
    width: 21px;
    height: 21px;
}

.record-button:hover:not(:disabled) {
    background: #60343a;
    box-shadow: 0 0 12px #e34d5520;
}

/* Kompaktere Session-Informationen */

.session-strip {
    padding: 10px 15px;
    flex-shrink: 0;
}

.monitor-footer,
.statusbar {
    flex-shrink: 0;
}

/* Professionelles Scrollbar-Design */

.file-list,
.properties-panel {
    scrollbar-width: thin;
    scrollbar-color: #484e50 #242627;
}

.file-list::-webkit-scrollbar,
.properties-panel::-webkit-scrollbar {
    width: 6px;
}

.file-list::-webkit-scrollbar-track,
.properties-panel::-webkit-scrollbar-track {
    background: #242627;
}

.file-list::-webkit-scrollbar-thumb,
.properties-panel::-webkit-scrollbar-thumb {
    background: #484e50;
    border-radius: 3px;
}

/* Desktop: gesamtes Studio im Browserfenster */

@media (min-width: 1001px) {

    :global(body) {
        overflow: hidden;
    }

    .studio {
        height: 100dvh;
        min-height: 0;
        overflow: hidden;
    }

    .workspace {
        flex: 1;
        min-height: 0;
        overflow: hidden;
        grid-template-rows: minmax(0, 1fr);
        grid-template-columns:
            220px
            minmax(0, 1fr)
            260px;
    }

    .files-panel {
        min-height: 0;
        overflow: hidden;
    }

    .file-list {
        flex: 1;
        min-height: 0;
        overflow-y: auto;
    }

    .files-bottom {
        flex-shrink: 0;
    }

    .properties-panel {
        min-height: 0;
        overflow-y: auto;
        overflow-x: hidden;
    }

    .properties-panel > * {
        flex-shrink: 0;
    }

    .properties-panel > .panel-heading {
        position: sticky;
        top: 0;
        z-index: 5;
    }

    .editor {
        min-height: 0;
        overflow: hidden;
    }

    .monitor {
        flex: 1;
        min-height: 0;
        overflow: auto;
    }

    .standby-content {
        padding: 15px;
    }

    .standby-icon {
        width: 62px;
        height: 62px;
        margin-bottom: 14px;
    }

    .standby-content p {
        margin: 8px 0 18px;
    }

    .transport {
        flex-wrap: nowrap;
    }

    .error-message {
        flex-shrink: 0;
        max-height: 90px;
        overflow-y: auto;
    }

    .statusbar {
        min-height: 27px;
    }
}

/* Kleinere Laptops */

@media (min-width: 1001px) and (max-width: 1250px) {

    .workspace {
        grid-template-columns:
            190px
            minmax(0, 1fr)
            230px;
    }

    .transport-description {
        display: none;
    }

    .transport {
        gap: 10px;
        padding: 12px;
    }
}

/* Kleine Bildschirmhöhe */

@media (min-width: 1001px) and (max-height: 700px) {

    .session-strip {
        display: none;
    }

    .standby-icon {
        width: 48px;
        height: 48px;
        margin-bottom: 10px;
    }

    .standby-content h2 {
        font-size: 16px;
    }

    .transport {
        padding: 10px 15px;
    }
}

/* Tablets und Smartphones */

@media (max-width: 1000px) {

    :global(body) {
        overflow: auto;
    }

    .studio {
        min-height: 100dvh;
        height: auto;
    }
}
</style>