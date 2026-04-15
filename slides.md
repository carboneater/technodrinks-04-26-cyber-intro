---
theme: seriph
background: pirate.jpg
class: text-center
highlighter: shiki
lineNumbers: false
info: |
  ## Préambule à Antoine
drawings:
  persist: false
transition: null
title: Introduction 
mdc: true
---

# Ah ces pirates!

Qui corrompent mon approvisionnement!

<div class="abs-b">Photo: <a href="https://unsplash.com/@dwhite24?utm_source=unsplash&utm_medium=referral&utm_content=creditCopyText">Donna White</a> on <a href="https://unsplash.com/photos/a-skull-and-crossbone-on-top-of-a-pile-of-coffee-beans-VyvKjzZJq-E?utm_source=unsplash&utm_medium=referral&utm_content=creditCopyText">Unsplash</a></div>

---

# ToC

- Je vous l'avais dit (Supply Chain Attacks en 2025)
- Je vous l'avais dit (Les défenses tiennent)
- Je vous l'avais dit (Les cibles changent)
- L'attaque Trivy
- Je vous l'avais dit (PostHog)
- Je vous l'avais dit (Mécanismes de défense)
- J'ai hâte d'entendre la présentation d'Antoine!


---

# Je vous l'avais dit

## Supply Chain Attacks en 2025

```mermaid
flowchart LR

P([🏴‍☠️]):::pirate
D([Dev])

P -->|🎣|D
D-->|🎫|P

D -->|🎫| G[GithHub] -->|🎫| N[NPM]
P -->|🎫 + 🦠|N

linkStyle 2,3 font-size:24px,stroke:green;
linkStyle 0,1,4 font-size:24px,stroke:red;

classDef pirate font-size:24px,stroke:red;
```

---

# Je vous l'avais dit

## Les défenses tiennent

```mermaid
flowchart LR

P([🏴‍☠️]):::pirate
D([Dev])

P -->|🎣|D
D-->|🎫|P

D -->|🎫| G[GithHub] ==> |🔒| N[NPM]
P --x|🎫 + 🦠|N

linkStyle 2,3 font-size:24px,stroke:green;
linkStyle 0,1,4 font-size:24px,stroke:red;
linkStyle 4 font-size:24px,stroke-dasharray:4 4;

classDef pirate font-size:24px,stroke:red;
```

---

# Je vous l'avais dit

## Les cibles changent

```mermaid
flowchart LR

P([🏴‍☠️]):::pirate
D([Dev])

P -->|🎣|D
D-->|🎫|P

D -->|🎫| G[GithHub] ==> |🔒| N[NPM]
P -->|🎫 + 🦠|G

linkStyle 2,3 font-size:24px,stroke:green;
linkStyle 0,1,4 font-size:24px,stroke:red;

classDef pirate font-size:24px,stroke:red;
```

---

# L'attaque Trivy

## Une attaque sans phishing?

```mermaid
flowchart LR

P([🏴‍☠️]):::pirate
D([Dev])

D -->|🎫| G[GithHub] ==> |🔒| N[NPM]
P -->|🦠|G

linkStyle 0,1 font-size:24px,stroke:green;
linkStyle 2 font-size:24px,stroke:red;

classDef pirate font-size:24px,stroke:red;
```

---

# Trivy

<p>Find vulnerabilities, <span v-mark.underline.red>misconfigurations,</span> secrets, SBOM in containers, Kubernetes, <span v-mark.circle.red>code repositories,</span> clouds and more</p>

<div v-click="1" class="text-4xl"><center>Spoiler Alert!</center></div>

<div class="abs-br">Source: https://github.com/aquasecurity/trivy?tab=readme-ov-file</div>

---



---
layout: end
class: text-center
---

# Sans plus tarder

Sources:

- https://www.aquasec.com/blog/trivy-supply-chain-attack-what-you-need-to-know/
- https://www.paloaltonetworks.com/blog/cloud-security/trivy-supply-chain-attack/

<PoweredBySlidev/>
