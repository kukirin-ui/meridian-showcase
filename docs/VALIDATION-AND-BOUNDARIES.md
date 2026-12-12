# What Meridian needs, and what it does not claim

## What it needs

| Feature | Needs |
|---|---|
| The apps | Android 11 or newer |
| System settings without root | Wireless debugging, paired once with Core |
| Termux features | Termux (from F-Droid or GitHub), and Termux:API for some phone features |
| Local AI | A GGUF model on the phone; Core sets up llama.cpp in Termux |
| GPU models | A Vulkan-capable GPU driver |
| Online models | Your own provider key, switched on by you |
| Hard offline | Android's VPN slot |

## Honest limits

- The helper is not root. Some phone makers lock settings even for it; the apps say when a setting is locked.
- A control on screen is not a promise that every phone allows it.
- The Sandbox is a place to test code, not a jail for hostile code.
- A model's answer is a suggestion until a real run or check proves it.
- Benchmark numbers belong to the phone, model and settings they were measured with.
- Public issues are visible to everyone: never post keys, tokens or private logs.
