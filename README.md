# Admuse Video

Turn a product brief into a finished ad you can still edit. Start with product assets or a reference clip and get a playable MP4 with an editable canvas or HTML project.

[Project website and demos](https://admuse-theater.danachartgpt.chatgpt.site/) · [H3-Muse](https://huggingface.co/rakowang089/H3-Muse) · [AdMuse platform](https://admuse.qq.com/#/index)

## Install the agent skill

The skills installer requires Node.js 22.20 or later. Install Admuse Video for your agents:

```sh
npx skills add ad-muse/admuse-video -g
```

Then ask your agent to make a beauty ad. Attach a product photo if you have one. [The skill](admuse-video/SKILL.md) uses the image and video tools already available in your session. When video generation is unavailable, it can adapt a bundled sample with the product image and render it locally.

## Use the command line

From a source checkout, install the Python engine and find the fashion-promo sample:

```sh
python -m pip install ./admuse-video
vk lookup sample --tag "时尚促销"
```

After installing the skill, you can also pass the installed skill directory to pip. Local rendering uses FFmpeg and Chrome or Chromium. [First-start guide](admuse-video/docs/first-start.md) · [VideoKit documentation](admuse-video/docs/index.md)

## Run Studio locally

From the source checkout, use Python 3.12+ and Node.js:

```sh
python -m pip install ./admuse-video -r studio/requirements.txt
npm ci --prefix admuse-video/node
npm ci --prefix studio/frontend
npm run build --prefix studio/frontend
cd studio
python -m server --workspace ./workspace
```

Open [http://127.0.0.1:8877](http://127.0.0.1:8877). Studio supports an editable canvas, shot replacement and preview. Configure the model services you use through the [first-start guide](admuse-video/docs/first-start.md).

## License

Code is licensed under [Apache-2.0](LICENSE). See [attribution and third-party notices](admuse-video/NOTICE).
