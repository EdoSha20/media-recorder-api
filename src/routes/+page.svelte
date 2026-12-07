<script>
    let video;
    let stream = $state(null);
    let error = $state('');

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
</script>

<svelte:head>
    <title>Media Studio</title>
</svelte:head>

<main class="min-h-screen bg-slate-950 text-white p-8">

    <div class="max-w-3xl mx-auto">

        <h1 class="text-4xl font-bold text-center mb-6">
            Media Studio
        </h1>

        <video
            bind:this={video}
            autoplay
            muted
            playsinline
            class="w-full aspect-video bg-black rounded-xl"
        ></video>

        <div class="flex justify-center gap-4 mt-6">

            <button
                onclick={startCamera}
                disabled={!!stream}
                class="bg-indigo-600 px-6 py-3 rounded-lg disabled:opacity-50"
            >
                Start Camera
            </button>

            <button
                onclick={stopCamera}
                disabled={!stream}
                class="bg-red-600 px-6 py-3 rounded-lg disabled:opacity-50"
            >
                Stop Camera
            </button>

        </div>

        {#if error}
            <p class="text-red-400 text-center mt-4">
                {error}
            </p>
        {/if}

    </div>

</main>