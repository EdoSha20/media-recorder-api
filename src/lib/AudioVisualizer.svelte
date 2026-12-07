
<script>
    import { onMount } from 'svelte';

    let { stream } = $props();

    let bars = $state(Array(40).fill(4));
    let level = $state(0);

    let audioContext;
    let analyser;
    let source;
    let animationFrame;

    onMount(() => {
        // AudioContext erstellen
        audioContext = new AudioContext();

        // Audiodaten analysieren
        analyser = audioContext.createAnalyser();
        analyser.fftSize = 256;

        // Mikrofon mit dem Analyser verbinden
        source = audioContext.createMediaStreamSource(stream);
        source.connect(analyser);

        const data = new Uint8Array(
            analyser.frequencyBinCount
        );

        function animate() {
            // Aktuelle Frequenzdaten lesen
            analyser.getByteFrequencyData(data);

            // Höhe der 40 Balken berechnen
            bars = Array.from({ length: 40 }, (_, i) => {
                const value = data[i];

                return Math.max(4, value / 255 * 100);
            });

            // Durchschnittlichen Signalpegel berechnen
            const average = data.reduce(
                (sum, value) => sum + value, 0
            ) / data.length;

            level = Math.round(average / 255 * 100);

            // Animation wiederholen
            animationFrame = requestAnimationFrame(animate);
        }

        audioContext.resume().catch(console.error);

        animate();

        // Ressourcen freigeben
        return () => {
            cancelAnimationFrame(animationFrame);
            source.disconnect();
            analyser.disconnect();
            audioContext.close();
        };
    });
</script>

<div class="w-full px-6">

    <!-- Audiobalken -->
    <div
        class="flex items-center justify-center gap-1 h-28 sm:h-36"
        aria-hidden="true"
    >
        {#each bars as height}
            <div
                class="flex-1 max-w-2 rounded-full bg-gradient-to-t from-violet-700 to-violet-300"
                style:height={`${height}%`}
            ></div>
        {/each}
    </div>

    <!-- Signalpegel -->
    <div class="mt-5 max-w-xs mx-auto">

        <div class="flex justify-between text-xs text-zinc-400 mb-2">
            <span>Signal level</span>
            <span>{level}%</span>
        </div>

        <div class="h-1.5 bg-zinc-800 rounded-full overflow-hidden">

            <div
                class="h-full rounded-full bg-violet-500"
                style:width={`${level}%`}
            ></div>

        </div>

    </div>

    <p class="text-center text-violet-400 text-sm mt-5">
        Microphone is active
    </p>

    <p class="text-center text-zinc-500 text-xs mt-2">
        Real-time audio visualization
    </p>

</div>
