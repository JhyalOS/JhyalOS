# Privacy

JhyalOS sends nothing about you or your files to anyone. You never need an
account with us.

## What a NAS contacts, and when

| What | When | Where it goes | What is sent |
|---|---|---|---|
| Updates | Only once an update source is set in **Control Panel → Updates**. Releases are on GitHub. | GitHub | A plain request for the list of versions. The request says `JhyalOS` and nothing else about the NAS. |
| Community apps | Only if you turn on the community catalogue in **App Center**. Then once a day. | GitHub, `JhyalOS/community-apps` | A plain download of the catalogue. |
| App downloads | When you install or update an app. | The registry the app comes from, such as Docker Hub or GitHub | The usual container download. |
| The clock | Unless you turn it off in **Control Panel → Date and time**. | Debian's public time servers | The usual time request. |
| Things you set up | Only what you turn on: offsite backup, a domain name, remote access, alert emails, the relay. | The service you chose | What that service needs, and nothing more. |

## What we keep

We run no servers of our own. Releases, the website and the community
catalogue are hosted on GitHub, which keeps its own logs under the
[GitHub privacy statement](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement).
We cannot see who downloads what.

## Things you choose to share

- **Support file.** Made only when you press the button in
  **Control Panel → System**. Names, addresses, passwords and file names are
  replaced first, and you read it before you send it anywhere.
- **Bug reports and issues** you open on GitHub are public.

Questions: open an issue on [JhyalOS/JhyalOS](https://github.com/JhyalOS/JhyalOS/issues).
