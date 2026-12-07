<script>
    let video;
    let stream = $state(null);
    let error = $state('');

    let recorder;
    let chunks = [];
    let recording = $state(false);
    let videoUrl = $state('');
    let fileName = $state('');

    // Kamera und Mikrofon starten
    async function startCamera() {
        try {
            error = '';

            stream = await navigator.mediaDevices.getUserMedia({
                video: true,
                audio: true
            });

            video.srcObject = stream;
        } catch {
            error = 'Kamera oder Mikrofon nicht verfügbar.';
        }
    }

    // Kamera und Mikrofon stoppen
    function stopCamera() {
        stream.getTracks().forEach(track => track.stop());
        video.srcObject = null;
        stream = null;
    }

    // Aufnahme starten
    function startRecording() {
        chunks = [];
        recorder = new MediaRecorder(stream);

        // Aufgenommene Daten sammeln
        recorder.ondataavailable = (event) => {
            chunks.push(event.data);
        };

        // Aufnahme verarbeiten
        recorder.onstop = () => {
            const blob = new Blob(chunks, {
                type: recorder.mimeType
            });

            // Alte URL freigeben
            if (videoUrl) {
                URL.revokeObjectURL(videoUrl);
            }

            // URL für Vorschau und Download erstellen
            videoUrl = URL.createObjectURL(blob);

            // Dateiformat bestimmen
            fileName = blob.type.includes('mp4')
                ? 'recording.mp4'
                : 'recording.webm';

            recording = false;
        };

        recorder.start();
        recording = true;
    }

    // Aufnahme stoppen
    function stopRecording() {
        if (recorder.state === 'recording') {
            recorder.stop();
        }
    }
</script>

<svelte:head>
    <title>Media Studio</title>
</svelte:head>

<main class="min-h-screen bg-slate-950 text-white p-8">

    <div class="max-w-3xl mx-auto">

        <h1 class="text-4xl font-bold text-center mb-6">
            Media Studio
        </h1>

        <h2 class="text-xl mb-3">Camera Preview</h2>

        <!-- Live-Vorschau -->
        <video
            bind:this={video}
            autoplay
            muted
            playsinline
            class="w-full aspect-video bg-black rounded-xl"
        ></video>

        <!-- Buttons -->
        <div class="flex flex-wrap justify-center gap-3 mt-6">

            <button
                onclick={startCamera}
                disabled={!!stream}
                class="bg-indigo-600 px-5 py-3 rounded-lg disabled:opacity-50"
            >
                Start Camera
            </button>

            <button
                onclick={stopCamera}
                disabled={!stream || recording}
                class="bg-slate-700 px-5 py-3 rounded-lg disabled:opacity-50"
            >
                Stop Camera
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

        <!-- Aufgenommene Videos -->
        {#if videoUrl}

            <h2 class="text-xl mt-8 mb-3">
                Recorded Video
            </h2>

            <video
                src={videoUrl}
                controls
                class="w-full rounded-xl"
            ></video>

            <!-- Download -->
            <a
                href={videoUrl}
                download={fileName}
                class="block bg-green-600 text-center px-5 py-3 rounded-lg mt-4"
            >
                Download Video
            </a>

        {/if}

    </div>

</main>