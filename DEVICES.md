# Device tests

These tests used the LATΞNT workspace on an Apple M4 Max with 48 GB of unified memory, macOS 27.2 and Chromium 156. The timers below cover one generation per row, with the files already saved. A smaller window still uses the Mac’s hardware.

| Model | Test | Size | Seed | Result |
| --- | --- | --- | --- | --- |
| Glass · Z-Image Turbo | Glass bird in the desktop layout | 512 × 512 | 7 | 24.5 s |
| Dusk · SoLordZ v2 | Origami crane in the 393 × 852 layout | 384 × 384 | 13 | 16.8 s |
| Glass · Z-Image Turbo | Blackout Mode on | 256 × 256 | 1397597312 | 11.8 s |

| [Glass bird](assets/glass-bird.png) | [Origami crane](assets/origami-crane.png) |
| :---: | :---: |
| ![Cobalt glass bird on a black stand](assets/glass-bird.png) | ![Origami crane with translucent wings at sunset](assets/origami-crane.png) |

These runs used different sizes. Use the same model, size, sample and device settings for a speed comparison. A narrow desktop window checks the layout only. On a phone or tablet, [use Link](LINK.md) to run Glass or Dusk on a paired computer.

## LATΞNT LABS editions

We also imported [Glass](https://huggingface.co/OpenLatentLab/LATENT-Glass) and [Dusk](https://huggingface.co/OpenLatentLab/LATENT-Dusk) from local files on the Mac. Glass generated a 512 × 512 PNG with seed 7 in 34.6 seconds. Dusk reused the same verified 335,304,388-byte decoder and generated a 384 × 384 PNG with seed 13 in 39.1 seconds. We ran each sample once.

We checked the **Verified** shield for all six editions after import. For Roam we used the 7.95 GB version. The shield confirms that the files match their expected checksums.

## Repeat the sample

1. On a computer, open [Models](https://openlatent.net/app/#models) and select **Images**. Choose **Glass** for the bird or **Dusk** for the crane.
2. Check the browser’s graphics support and storage estimate. Download the files once and let the app verify them.
3. Choose **Try sample**. Leave the prompt and size as supplied to reuse the sample seed, the number that controls the starting noise.
4. Select **Generate on device**. Record the time beside the finished image. For a more representative result, run it three times and use the middle value. Hardware and browser differences can change the pixels and the time.
5. To test a local run, turn off network access in [Blackout Mode](https://openlatent.net/app/#privacy). Return to Images and generate again. A change of size or prompt gives you a new seed.

## Link from a smaller screen

On a phone or tablet, choose **Models → Images**, select **Glass** or **Dusk**, then tap **Use Link**. The model files stay on your computer. If you started a download on your mobile device earlier, you can choose **Remove Glass** or **Remove Dusk**. Check the space shown and confirm to clear those files from that device.

We paired two separate browser sessions on the same M4 Max using a test account. The receiving window had a 402 × 822 viewport and no model files. This checks the transfer and mobile layout. The Mac ran all three models.

| Shared on the Mac | Checked on the receiving side |
| --- | --- |
| Think | A text reply and a follow-up that remembered a name |
| Glass · Z-Image Turbo | Saved 384 × 384 and 512 × 512 PNG files |
| Dusk · SoLordZ v2 | Saved a 384 × 384 PNG file |

To repeat this on your devices, open [Link](https://openlatent.net/app/#link) in the same account on both. Share a saved model from your computer, choose the computer on your phone and compare the six digits before accepting on each screen. Try a question or a picture. Check the model name, save the result, then disconnect on one device and check that the session ends on both.

In separate runs, another account couldn’t see the computer, and turning on Blackout in a third tab ended the connection.

## Check a chat model

1. In **Models → Text models**, open **Best for this device** and select the badge next to a model, such as **Check specs**.
2. Compare the space needed on disk with the memory the model may use while answering. The browser may leave some values unknown.
3. After the model is on your device, run **Test speed**. Keep the model, operating system, browser version and device alongside the measured tokens per second.

## Sharing results

[Suggest a result](https://github.com/OpenLatentLab/latent/pulls) by proposing a change to this file with the hardware, memory, browser, model, size and timing. Use a built-in example. Leave out account details, real prompts, screenshots of private work and device serial numbers.

For device compatibility questions, email [hello@openlatent.net](mailto:hello@openlatent.net) with your device, browser and model name.

[Installation](DESKTOP.md) · [Release notes](CHANGELOG.md) · [Private security reports](SECURITY.md)
