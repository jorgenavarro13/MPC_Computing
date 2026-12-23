# RAMC: private resource matching in the browser

RAMC pairs up four participants whose resources complement each other, without anyone revealing what they have.
Each participant runs in their own browser tab. The matching is computed with secure multi-party computation (MPC),
and each participant learns only who their partner is.

The example scenario is four countries looking for an ally based on defense, logistics, intelligence and diplomacy.

> Research prototype and student project. It has not had a security audit.

RAMC is an application built on [webSPDZ](https://github.com/tbuchs/webSPDZ), which compiles
[MP-SPDZ](https://github.com/data61/MP-SPDZ) to WebAssembly. We did not write either engine.
See [What we added](#what-we-added) and [Credits](#credits).

## How the matching works

1. Each participant enters four private values. A value above 10 is a surplus and a value below 10 is a deficit.
2. For each of the 6 possible pairs, the program computes how much of one side's deficit the other side's surplus covers.
3. Four participants can be split into two pairs in 3 ways. The program picks the best split, comparing in this order:
   1. more participants in a useful pair
   2. more deficit covered
   3. more individual needs helped
   4. smaller worst remaining deficit
4. Each participant receives their partner's number, or `-1` if the pairing would not help.

All of this runs on secret-shared values, including the comparisons. The program is
[`surplus_matching_private.mpc`](Programs/Source/surplus_matching_private.mpc).

## Architecture

```mermaid
flowchart TB
    web["Web server :8000<br/>HTML, JS, WebAssembly"]
    sig["Signaling server :8080<br/>WebRTC handshake"]
    subgraph peers["Four browsers, connected peer to peer"]
        P0 <--> P1
        P1 <--> P2
        P2 <--> P3
        P3 <--> P0
        P0 <--> P2
        P1 <--> P3
    end
    web -.->|page| peers
    sig -.->|setup only| peers
```

- **Protocol:** ATLAS, based on Shamir secret sharing, with 4 parties and threshold 1.
- **Transport:** MPC messages travel directly between browsers over WebRTC data channels.
- **Servers:** one serves the page and the other helps the browsers connect. Neither receives the private values.

## Security model

- Inputs stay private if at most **one** of the four participants tries to learn more than they should.
- Participants must follow the protocol. ATLAS is run here with passive security, so it does not protect against someone who modifies the program.
- Two participants who share their data with each other can recover the others' inputs.
- Your own result reveals a little by design: a useful partner has something you lack, or lacks something you have.
- You trust whoever hosts the page to serve the real code.

## Run the demo

The lobby, live inputs and Docker setup are on the [`Functional`](../../tree/Functional) branch.
You need Docker and Chrome 133+ or Firefox 134+.

```bash
git clone --branch Functional --single-branch https://github.com/jorgenavarro13/MPC_Computing.git
cd MPC_Computing
docker compose up --build
```

1. Open `https://localhost:8000` and `https://localhost:8080` once each, and accept the self-signed certificate.
2. Open `https://localhost:8000/atlas-lobby.html` in four tabs.
3. Enter the values in each tab and mark it as ready. The computation starts when all four are ready.

The interface is in Spanish. To use four computers on the same network, follow
[MULTI_DEVICE.md](../../blob/Functional/MULTI_DEVICE.md).

The `main` branch has the first version, which uses example inputs packed at build time and one URL per participant.

## Build from source

We build with **Emscripten 4.0.6** and WebAssembly exceptions enabled. Of the versions we tried, 5.0.7 crashed in the
browser and 6.0.10 failed to link.

```bash
source ~/emsdk/emsdk_env.sh
echo 'MY_CFLAGS += -fwasm-exceptions' > CONFIG.mine
./compile.py surplus_matching_private
make -B atlas-party.x -j2
```

The errors, their causes and the full steps are in [webSPDZ-ATLAS-changes.pdf](webSPDZ-ATLAS-changes.pdf).

## What we added

| Part | Where |
|---|---|
| Private matching program | `Programs/Source/surplus_matching_private.mpc` |
| Working ATLAS build for the browser, with the build problems documented | `atlas-party.*`, `webSPDZ-ATLAS-changes.pdf` |
| Lobby with automatic seats and live private inputs | `Functional` branch: `atlas-lobby.html`, `signaling_wss_server.js`, `local/testing-post.js` |
| Docker setup and multi-device guide | `Functional` branch: `docker-compose.yml`, `MULTI_DEVICE.md` |

The rest of the repository comes from webSPDZ and MP-SPDZ, including the benchmark data in `Paper-Benchmarks/`.

## Credits

- **RAMC:** Jorge Navarro and Ximena Villarreal, advised by Dr. Juan David Guarnizo Hernández.
  Presented at Expo Ingeniería, Tecnológico de Monterrey, in December 2026.
- **webSPDZ:** Thomas Buchsteiner, Karl W. Koch, Dragoș Rotaru and Christian Rechberger
  ([paper](https://eprint.iacr.org/2025/487), [original README](README_WEBSPDZ.md)).
- **MP-SPDZ:** Marcel Keller and contributors ([original README](README_MPSPDZ.md)).

License terms for webSPDZ and its components are in [License.txt](License.txt).
