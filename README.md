<img src="./assets/addis.svg" width="100%" alt="Zelalem Gizachew, software engineer in Addis Ababa, Ethiopia. A signal arcs over a futuristic city at dusk.">

<p align="center">
  <a href="https://zenonymous.lovable.app/"><strong>Portfolio</strong></a> ·
  <a href="https://shagiz-technologies.github.io/"><strong>Shagiz Technologies</strong></a> ·
  <a href="https://www.linkedin.com/in/zelalem-gizachew-28012a230/"><strong>LinkedIn</strong></a>
</p>

I’m **Zelalem Gizachew**, a **Software Engineer II at Safaricom Ethiopia**. I build payment APIs with Java and Spring Boot for our Fintech Digital Channels team.

I learned to code on an Android phone. When I couldn’t take it to school, I wrote code on paper. Now I build voice agents you can talk to in the languages I hear in Addis Ababa.

### <img src="./assets/voice.svg" width="30" height="30" align="absmiddle" alt=""> &nbsp; [AddisAI × LiveKit](https://github.com/ZelalemGizachew/agents/blob/95c0307fe92f66fd825c9b6a65db3a8c05b4d246/livekit-plugins/livekit-plugins-addisai/README.md)

I proposed [Python](https://github.com/livekit/agents/pull/6601) and [Node.js](https://github.com/livekit/agents-js/pull/2160) plugins for LiveKit Agents. They use AddisAI to recognize and synthesize speech in **Amharic, Afaan Oromo, and Tigrinya**.

<details>
<summary><strong>Why does one clip need two IDs?</strong></summary>

A connection can drop halfway through an audio clip. On retry, I reuse the AddisAI request ID so the provider can recognize the same clip. I give LiveKit a fresh ID so it can discard the partial audio from the first attempt.

[See the test that cuts the connection mid-clip](https://github.com/ZelalemGizachew/agents/blob/95c0307fe92f66fd825c9b6a65db3a8c05b4d246/tests/test_plugin_addisai_tts.py#L145-L210)

</details>

### <img src="./assets/vault.svg" width="30" height="30" align="absmiddle" alt=""> &nbsp; [TeleVault](https://github.com/Shagiz-Technologies/televault)

I built this open-source Android app with Flutter and Kotlin. It backs up photos and videos to private Telegram channels you control. Its [encrypted vault](https://github.com/Shagiz-Technologies/televault/blob/main/docs/vault-container-v3.md) processes large files in chunks.

<details>
<summary><strong>Does a rate limit survive a restart?</strong></summary>

If Telegram says to wait an hour, TeleVault stores the resume time in SQLite for that account. If you restart the app 20 minutes later, the upload queue waits another 40 minutes.

[Read the restart test](https://github.com/Shagiz-Technologies/televault/blob/c92c7cb4829411ca1beb066aad2545bad8cac595/test/telegram_reliability_service_test.dart#L60-L73) · [How uploads recover](https://github.com/Shagiz-Technologies/televault/blob/main/docs/telegram-reliability.md)

</details>

### <img src="./assets/transfer.svg" width="30" height="30" align="absmiddle" alt=""> &nbsp; [Wallet transfers](https://github.com/ZelalemGizachew/financial-application)

In this Spring Boot project, the wallet and transaction services each own a PostgreSQL database. RabbitMQ carries transaction events to a separate notification service.

<details>
<summary><strong>What if the credit times out?</strong></summary>

The debit succeeded, but the wallet service never confirmed the credit. My [transfer method](https://github.com/ZelalemGizachew/financial-application/blob/47309c20ac91514c525395f6236ae8b9ac2eeccf/transaction/src/main/java/com/zelalem/transaction/service/TransactionService.java#L28-L55) shows the limit of a local `@Transactional` boundary. It can’t roll back a remote wallet update.

The next change I’d make is to persist a transfer ID before the debit and give each leg its own idempotency key. On timeout, I’d check the credit by key before deciding whether to retry.

</details>

---

I’m open to **backend roles worldwide** and **open-source voice projects**. [Get in touch ↗](mailto:zelalemgizachew890@gmail.com)

<img src="./assets/night-train.svg" width="100%" alt="An Addis Ababa night train with three carriages. Its 72 windows encode a greeting. The bytes are transcribed below.">

<details>
<summary><strong>Decode the train</strong> · 72 windows · 9 bytes</summary>

Read the windows from left to right. Lit means `1` and dark means `0`. Group them into bytes of eight bits. Each carriage spells one UTF-8 character.

```python
lights = bytes.fromhex(
    "e1 88 b0  e1 88 8b  e1 88 9d"
)
print(lights.decode("utf-8"))
```

**ሰላም** (*selam*) means “peace” in Amharic. It’s also how I say hello.

</details>
