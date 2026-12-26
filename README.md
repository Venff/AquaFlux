<p align="center">
  <img src="./aquaflux.png" width="116" alt="A turquoise wave curling over a block of sand">
</p>

<h1 align="center">AquaFlux</h1>
<p align="center"><b>Water and sand physics for Minecraft Java</b><br>Fabric · 1.21.11 · Singleplayer</p>

Pour a stream down a staircase, then drop a bucket of sand into its path. Watch the water split around the growing mound. Each bucket adds 15,000 particles simulated in real time on your GPU.

<p align="center">
  <img src="./river.jpg" width="31%" alt="A stream cascading down a stone channel in the taiga">
  <img src="./sand.jpg" width="31%" alt="Falling sand building a mound on dry stone">
  <img src="./pool.jpg" width="31%" alt="A mound of sand forming in the middle of a pool">
</p>

## Play the beta

1. Install [Fabric Loader](https://fabricmc.net/use/installer/) for **Minecraft Java 1.21.11**. Use Loader 0.18.1 or newer, Java 21 or newer, and a GPU with OpenGL 4.5 support.
2. Open **Releases** on this repository. Under **Assets**, download the AquaFlux `.jar` file. The automatic *Source code* archives contain the project page only.
3. Download [Fabric API for 1.21.11](https://modrinth.com/mod/fabric-api/versions?g=1.21.11). Close the game and put both JARs in your Fabric profile’s `mods` folder. Remove any older AquaFlux JAR first.
4. Launch Fabric and open a **singleplayer Creative** world. Look for **Realistic Water Bucket** and **Realistic Sand Bucket** under Tools & Utilities. Right-click a block to pour.

AquaFlux adds separate buckets. Ordinary Minecraft water and sand keep their usual behavior. Simulated particles clear when you leave a world or switch dimensions.

## Try it in a minute

Dig a shallow pool. Pour in two buckets of water, then one bucket of sand. Press **J** to freeze the splash and walk around it. Resume the simulation and use a pump and a drain from the Redstone Blocks tab to turn the pool into a stream.

| Action | Default key |
| --- | --- |
| Open settings | Right Shift |
| Pause or resume physics | J |
| Clear simulated water | X |
| Toggle player collisions | K, usually U with Iris |

You can rebind these keys in Minecraft’s Controls menu. Start with one bucket and lower the physics frequency if performance drops.

## Lighting

The screenshots use [Iris](https://modrinth.com/mod/iris), [Sodium](https://modrinth.com/mod/sodium) and [Complementary Reimagined](https://modrinth.com/shader/complementary-reimagined). All three are optional. For the lighting shown here, keep the shader pack’s original filename, `ComplementaryReimagined_r5.10.1.zip`. Other packs use an approximation based on the rendered scene.

<details>
<summary>Установка и управление на русском</summary>

Нужны Minecraft Java 1.21.11, Fabric Loader от 0.18.1, Java от 21 и видеокарта с OpenGL 4.5. Поддерживается одиночная игра.

1. В разделе **Releases** открой выпуск и скачай файл AquaFlux с расширением `.jar` из **Assets**.
2. Скачай [Fabric API для 1.21.11](https://modrinth.com/mod/fabric-api/versions?g=1.21.11). Закрой игру. Положи оба JAR в папку `mods` профиля Fabric, убрав предыдущую версию AquaFlux.
3. Открой творческий мир и возьми специальные вёдра воды и песка во вкладке инструментов. Нажми ПКМ по блоку. Обычные вёдра Minecraft работают как прежде.

Правый Shift открывает настройки, J ставит физику на паузу, X убирает воду. Столкновения с игроком переключаются клавишей K, с Iris обычно используется U. При смене измерения и выходе из мира частицы исчезают.

</details>

---

This repository hosts downloads and documentation. AI tools contributed to development and artwork. The screenshots are in-game captures.

Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft.
