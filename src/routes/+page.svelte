<script>
    import { onDestroy } from 'svelte';

    let video;
    let stream = $state(null);
    let error = $state('');
    let mode = $state('video');

    let recorder;
    let chunks = [];
    let recording = $state(false);
    let mediaUrl = $state('');
    let fileName = $state('');
    let recordedMode = $state('video');
    let starting = $state(false);
    let destroyed = false;

    // Kamera und Mikrofon starten
    async function startMedia() {
        starting = true;
        error = '';

        try {
            const newStream = await navigator.mediaDevices.getUserMedia({
                video: mode === 'video',
                audio: true
            });

            if (destroyed) {
                newStream.getTracks().forEach(track => track.stop());
                return;
            }

            stream = newStream;

            if (mode === 'video') {
                video.srcObject = stream;
            }
        } catch {
            error = 'Kamera oder Mikrofon nicht verfügbar.';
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
    }

    // Aufnahme starten
    function startRecording() {
        try {
            error = '';
            chunks = [];

            recorder = new MediaRecorder(stream);

            // Aufgenommene Daten sammeln
            recorder.ondataavailable = (event) => {
                if (event.data.size > 0) {
                    chunks.push(event.data);
                }
            };

            // Aufnahmefehler behandeln
            recorder.onerror = () => {
                error = 'Bei der Aufnahme ist ein Fehler aufgetreten.';
            };

            // Aufnahme verarbeiten
            recorder.onstop = () => {
                recording = false;

                if (destroyed) return;

                const blob = new Blob(chunks, {
                    type: recorder.mimeType
                });

                if (blob.size === 0) {
                    error = 'Die Aufnahme ist leer.';
                    return;
                }

                if (mediaUrl) {
                    URL.revokeObjectURL(mediaUrl);
                }

                mediaUrl = URL.createObjectURL(blob);
                recordedMode = mode;

                if (blob.type.includes('mp4')) {
                    fileName = mode === 'video'
                        ? 'recording.mp4'
                        : 'recording.m4a';
                } else if (blob.type.includes('ogg')) {
                    fileName = 'recording.ogg';
                } else {
                    fileName = 'recording.webm';
                }
            };

            recorder.start();
            recording = true;

        } catch {
            error = 'Aufnahme konnte nicht gestartet werden.';
        }
    }

    // Aufnahme stoppen
    function stopRecording() {
        if (recorder && recorder.state === 'recording') {
            recorder.stop();
        }
    }

    // Ressourcen beim Verlassen der Seite freigeben
    onDestroy(() => {
        destroyed = true;

        stopRecording();
        stopMedia();

        if (mediaUrl) {
            URL.revokeObjectURL(mediaUrl);
        }
    });
</script>

<svelte:head>
    <title>Media Studio</title>
</svelte:head>

<main class="min-h-screen bg-slate-950 text-white p-8">

    <div class="max-w-3xl mx-auto">

        <h1 class="text-4xl font-bold text-center mb-2">
            Media Studio
        </h1>

        <p class="text-slate-400 text-center mb-8">
            Record, preview and download.
        </p>

        <!-- Aufnahmemodus auswählen -->
        <div class="flex justify-center gap-4 mb-6">

            <button
                onclick={() => mode = 'video'}
                disabled={!!stream || starting}
                class="px-8 py-3 rounded-lg
                {mode === 'video' ? 'bg-indigo-600' : 'bg-slate-800'}"
            >
                Video
            </button>

            <button
                onclick={() => mode = 'audio'}
                disabled={!!stream || starting}
                class="px-8 py-3 rounded-lg
                {mode === 'audio' ? 'bg-indigo-600' : 'bg-slate-800'}"
            >
                Audio
            </button>

        </div>

        <!-- Live-Vorschau -->
        {#if mode === 'video'}

            <h2 class="text-xl mb-3">Camera Preview</h2>

            <video
                bind:this={video}
                autoplay
                muted
                playsinline
                class="w-full aspect-video bg-black rounded-xl"
            ></video>

        {:else}

            <div class="bg-slate-900 rounded-xl p-16 text-center">

                <p class="text-5xl mb-4">🎙️</p>

                <h2 class="text-xl font-semibold">
                    Audio Recorder
                </h2>

                <p class="text-slate-400 mt-2">
                    {stream ? 'Microphone active' : 'Microphone inactive'}
                </p>

            </div>

        {/if}

        <!-- Steuerung -->
        <div class="flex flex-wrap justify-center gap-3 mt-6">

            <button
                onclick={startMedia}
                disabled={!!stream || starting}
                class="bg-indigo-600 px-5 py-3 rounded-lg disabled:opacity-50"
            >
                {mode === 'video' ? 'Start Camera' : 'Start Microphone'}
            </button>

            <button
                onclick={stopMedia}
                disabled={!stream || recording}
                class="bg-slate-700 px-5 py-3 rounded-lg disabled:opacity-50"
            >
                {mode === 'video' ? 'Stop Camera' : 'Stop Microphone'}
            </button>

            <button
                onclick={startRecording}
                disabled={!stream || recording}
                class="bg-red-600 px-5 py-3 rounded-lg disabled:opacity-50"
            >
                Start Recording
            </button>

            <button
                onclick={stopRecording}
                disabled={!recording}
                class="bg-slate-700 px-5 py-3 rounded-lg disabled:opacity-50"
            >
                Stop Recording
            </button>

        </div>

        <!-- Aufnahmestatus -->
        {#if recording}
            <p class="text-red-400 text-center mt-4">
                ● Recording...
            </p>
        {/if}

        <!-- Fehlermeldung -->
        {#if error}
            <p class="text-red-400 text-center mt-4">
                {error}
            </p>
        {/if}

        <!-- Vorschau der Aufnahme -->
        {#if mediaUrl}

            <h2 class="text-xl mt-8 mb-3">
                Recorded {recordedMode === 'video' ? 'Video' : 'Audio'}
            </h2>

            {#if recordedMode === 'video'}

                <video
                    src={mediaUrl}
                    controls
                    class="w-full rounded-xl"
                ></video>

            {:else}

                <audio
                    src={mediaUrl}
                    controls
                    class="w-full"
                ></audio>

            {/if}

            <!-- Download -->
            <a
                href={mediaUrl}
                download={fileName}
                class="block bg-green-600 text-center px-5 py-3 rounded-lg mt-4"
            >
                Download {recordedMode === 'video' ? 'Video' : 'Audio'}
            </a>

        {/if}

    </div>

</main>