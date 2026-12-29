# LATΞNT Link

**Your phone asks. Your computer answers.** Use a model that’s too big for your phone, or draw a picture without downloading several gigabytes to a second device.

[**Open Link**](https://openlatent.net/app/#link) · [Install on a computer](DESKTOP.md) · [See the test results](DEVICES.md#link-from-a-smaller-screen)

<p align="center">
  <a href="assets/link-computer.png"><img src="assets/link-computer.png" width="70%" alt="The Mac is ready to share Think, Z-Image Turbo and SoLordZ v2." /></a>
  <a href="assets/link-result.png"><img src="assets/link-result.png" width="26%" alt="The receiving screen shows a whale drawn by Z-Image Turbo and a Save PNG button." /></a>
</p>

*One Mac, two browser sessions. The phone-sized window received this 512 × 512 picture without downloading a model.*

## Pair your devices

1. **On your computer**, sign in and save a model in [Models](https://openlatent.net/app/#models). Open **Link → Share models**, choose what to share and select **Start Link**. Keep that window open and the computer awake.
2. **On your phone**, sign in to the same LATΞNT account. Open **Models → Link** and tap your computer.
3. **On both screens**, compare all six digits. Select **Codes match** on each device only if the numbers agree. If they differ, close Link on both and start again.

## Try a conversation or a picture

- **Text** · Choose a shared text model. Ask a question, then follow up. Link can use up to six previous text exchanges in this session.
- **Images** · Choose a shared image model and a square size. Describe the entire picture in one prompt. Tap the finished image to enlarge it, then choose **Save PNG**.

**Stop** cancels a request. **Disconnect** ends sharing. You can still copy a finished reply or save a picture on your phone until you close Link or pair again. **Clear** removes the conversation from both sides.

## Where the work happens

```mermaid
flowchart LR
    A["Phone"] -->|Message or image prompt| B["Your Mac or PC"]
    B -->|Reply or picture| A
    B --- C["Selected local model"]
```

LATΞNT checks your account and keeps the pairing active. [Cloudflare STUN](https://developers.cloudflare.com/realtime/turn/) helps the devices find a direct route. They exchange network addresses. Prompts and results travel between the devices over an [encrypted WebRTC connection](https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API/Using_data_channels). Your regular chats, notes and files stay separate.

## If your computer doesn’t appear

Check the account on both devices. Make sure **Network access** is enabled on each, start a fresh Link on the computer, then tap **Check again** on the phone. Some networks block direct connections. Try the same Wi-Fi on both devices.

Turning on **Blackout** on either side ends Link. When you’re ready to reconnect, turn network access back on and pair again.

Still stuck? Email [hello@openlatent.net](mailto:hello@openlatent.net) with the two device types and the step that failed. Keep pairing codes, private links and conversation text on your devices.
