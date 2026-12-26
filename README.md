# Tekken 6 — Android Recomp

Tekken 6 de Xbox 360 recompilado estaticamente para Android arm64. Código nativo, sem emulação.

> # ⚠️ VERSÃO BETA — ainda em desenvolvimento. Melhorias a caminho nas próximas versões.

## Pré-compilação de shaders e pipelines

Na primeira abertura, **todos os shaders e pipelines são pré-compilados uma única vez e salvos em cache**, com barrinha de progresso real — no banco principal do jogo são **29.392 containers de vertex + pixel shader (5.814 códigos únicos)**. Isso demora um pouco na primeira vez, é normal. Da segunda abertura em diante o port só lê o cache e entra direto, sem recompilar e sem engasgo de shader no meio da luta.

## Desempenho, resolução e compatibilidade

- **60 FPS reais**, sem frame generation: menu a 60 FPS e luta a 60 na maior parte do tempo no Galaxy S24 FE (Exynos 2400e, Xclipse 940). Tela de **120 Hz** aproveitada na apresentação.
- **Resolução ajustável pra menor e pra maior:** o jogo altera a resolução tanto pra menor quanto pra maior, pra priorizar **desempenho ou qualidade**. **Resolução interna** 1024×576 (original), 768×432 (leve) ou 640×360 (mais leve) pra desempenho; pra qualidade, resolução interna menor + **escala de desenho até 3×**. Offscreen 1024×1024 ou 512×512, escala de desenho 1×/2×/3×, limite de FPS 60/30/sem limite.
- **Aba Desempenho completa:** driver Vulkan, afinidade de núcleos Exynos, present FIFO/Mailbox, submit Vulkan, qualidade de textura, threads de pipeline, MSAA 2×, anisotrópico 8× e modo eco.
- **Compatibilidade:** Android 10 ou superior, arm64 (64 bits), GPU com Vulkan.

## Suporte a GPU e drivers embutidos no APK

Os drivers já vão **embutidos no APK**, sem precisar baixar nada por fora:

- **Adreno** (Snapdragon) — driver **Turnip embutido no APK** / Sistema
- **Mali** (MediaTek, Unisoc e outros) — driver **Mali embutido no APK** / Sistema
- **Xclipse** (Samsung Exynos) — driver **RADV embutido no APK**

Cada driver só funciona na sua GPU correspondente. O padrão é **Sistema (recomendado)**; a troca de driver fica em Configurações e só vale ao reiniciar o jogo.

**Download:** baixe o APK na [release Beta 1.0](../../releases/latest).

Você precisa dos seus próprios arquivos do jogo (pasta extraída, `.xex` ou ISO) — nenhum arquivo do jogo vai dentro do APK. O launcher lê direto da pasta que você escolher, sem copiar os dados.

Créditos:

**73suave** — desenvolvedor
- GitHub: [@netherfiles](https://github.com/netherfiles)
- Instagram: [@73suave_](https://www.instagram.com/73suave_)
- YouTube: [@73suave](https://youtube.com/@73suave)

**Hiago / PortsDroid** — desenvolvedor
- GitHub: [@Portsgamedroid](https://github.com/Portsgamedroid)
- Instagram: [@yagoplaygames](https://www.instagram.com/yagoplaygames)
- YouTube: [@mobileemulation](https://youtube.com/@mobileemulation)
- Catálogo PORTS DROID: [Ports Droid](https://www.mediafire.com/file/lx8pgmoty5swaby/PORTS+DROID.apk/file)

---

Tekken 6 (Xbox 360) statically recompiled for Android arm64. Native code, no emulation.

> # ⚠️ BETA VERSION — still in development. Improvements are coming in future versions.

## Shader and pipeline pre-compilation

On first launch, **all shaders and pipelines are pre-compiled once and saved to cache**, with a real progress bar — **29,392 vertex + pixel shader containers (5,814 unique shader programs)** in the game's main data bank. This takes a while the first time, that is normal. From the second launch on, the port just reads the cache and goes straight in, with no recompiling and no shader stutter mid-fight.

## Performance, resolution and compatibility

- **Real 60 FPS**, no frame generation: 60 FPS in menus and 60 FPS in fights most of the time on the Galaxy S24 FE (Exynos 2400e, Xclipse 940). **120 Hz** displays are used for frame presentation.
- **Resolution adjustable both lower and higher:** the game changes resolution both lower and higher, to prioritize **performance or quality**. **Internal resolution** 1024×576 (original), 768×432 (light) or 640×360 (lighter) for performance; for quality, lower internal resolution + **draw scale up to 3×**. Offscreen 1024×1024 or 512×512, draw scale 1×/2×/3×, FPS limit 60/30/unlimited.
- **Full Performance tab:** Vulkan driver, Exynos core affinity, FIFO/Mailbox present, Vulkan submit, texture quality, pipeline threads, MSAA 2×, anisotropic 8× and eco mode.
- **Compatibility:** Android 10 or newer, arm64 (64-bit), Vulkan-capable GPU.

## GPU support and drivers built into the APK

The drivers are already **built into the APK**, with nothing extra to download:

- **Adreno** (Snapdragon) — **Turnip driver built into the APK** / System
- **Mali** (MediaTek, Unisoc and others) — **Mali driver built into the APK** / System
- **Xclipse** (Samsung Exynos) — **RADV driver built into the APK**

Each driver only works on its matching GPU. The default is **System (recommended)**; driver switching is in Settings and only applies after restarting the game.

**Download:** get the APK from the [Beta 1.0 release](../../releases/latest).

You need your own copy of the game files (extracted folder, `.xex` or ISO) — no game files are included in the APK. The launcher reads directly from the folder you pick, without copying your data.

Credits:

**73suave** — developer
- GitHub: [@netherfiles](https://github.com/netherfiles)
- Instagram: [@73suave_](https://www.instagram.com/73suave_)
- YouTube: [@73suave](https://youtube.com/@73suave)

**Hiago / PortsDroid** — developer
- GitHub: [@Portsgamedroid](https://github.com/Portsgamedroid)
- Instagram: [@yagoplaygames](https://www.instagram.com/yagoplaygames)
- YouTube: [@mobileemulation](https://youtube.com/@mobileemulation)
- PORTS DROID catalog: [Ports Droid](https://www.mediafire.com/file/lx8pgmoty5swaby/PORTS+DROID.apk/file)
