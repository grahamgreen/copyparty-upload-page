# copyparty-upload-page

A one-button upload page for [copyparty](https://github.com/9001/copyparty): made for phones, works in the browser.
Tap **Upload**, pick photos or files, and get a link to each one with a **Copy** button.

<img src="screenshot.png" width="320" alt="The page on a phone: a large Upload button, and below it two uploaded files, each with its link and a Copy button">

- One HTML file. No build step, no dependencies, nothing loaded from anywhere else.
- Uploads are chunked and resumable. It uses copyparty's own upload protocol (up2k), so a dropped
  connection or a reverse proxy that cuts long requests does not lose the upload.
- The link shows the name copyparty stored, and appears only once the whole file is there.
- copyparty serves the page, so its logins and permissions apply as usual.

## Setup

Put `index.html` in a folder of its own, and share that folder next to the one that takes uploads:

```sh
mkdir upload-page inbox
cp /path/to/index.html upload-page/
python3 copyparty-sfx.py -e2dsa -v ./upload-page:/up:h -v ./inbox:/inbox:rw
```

Then open <http://localhost:3923/up/>.

- **`h` is what makes `/up/` open the page.** With `r`, copyparty shows a file list instead.
- **This example lets anyone who can reach it upload and read.** [`examples/copyparty.conf`](examples/copyparty.conf) has a login.
- **From a phone, use HTTPS.** Browsers only offer the hashing this page needs over HTTPS or on
  localhost. copyparty answers `https://` on the same port, with a certificate your phone will warn
  about; a real certificate avoids the warning.

There are also examples for [Docker Compose](examples/docker-compose.yml) and [Kubernetes](examples/kubernetes.yaml).

## Choosing the folder

Uploads go to `inbox`, next to the page's own folder. To change that, either:

- edit `FOLDER` at the top of the script in `index.html`, or
- add `?to=` to the address: `https://files.example.com/up/?to=/photos/`

Keep the `/` after `up`, or copyparty drops the `?to=`. It can only name a folder on the same
server, and copyparty still decides who may upload there.

## Optional: open the page at the bare address

In a reverse proxy, redirect only `/`:

```
location = / { return 302 /up/; }    # nginx
redir / /up/                         # Caddy
```

## Upgrading copyparty

Tested with copyparty **v1.20.29**. The upload protocol is copyparty's own and can change between
versions. Before upgrading, compare `bin/u2c.py` in the two versions: the chunk sizes and the
`X-Up2k` headers must match what `index.html` does.

## Limits

- The list holds only what you uploaded since opening the page. **All files** opens copyparty's view.
- iOS stops uploads when the phone locks. The page asks to keep the screen on, and an upload that
  was cut off continues if you pick the same file again.

## License

[MIT](LICENSE), the same as copyparty. This is a separate project, not part of copyparty.
