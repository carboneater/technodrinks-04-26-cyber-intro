---
theme: seriph
background: pirate.jpg
class: text-center
hideInToc: true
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
hideInToc: true
---

# ToC

<Toc minDepth="1" maxDepth="1" />

---
layout: section
level: 1
---

# Je vous l'avais dit!

---
level: 2
---

# Supply Chain Attacks en 2025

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
level: 2
---

# Les défenses tiennent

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
level: 2
---

# Les cibles changent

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
layout: section
level: 1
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
level: 2
---

# Trivy

<p>Find vulnerabilities, <span v-mark.underline.red>misconfigurations,</span> secrets, SBOM in containers, Kubernetes, <span v-mark.circle.red>code repositories,</span> clouds and more</p>

<div v-click="1" class="text-4xl"><center>Spoiler Alert!</center></div>

<div class="abs-br">Source: https://github.com/aquasecurity/trivy?tab=readme-ov-file</div>

---
level: 2
---

# Étape 1: Exploiter GitHub

<ul>
  <li v-click>Forker le projet</li>
  <li v-click>Créer un payload d'exfiltration de secret</li>
  <li v-click>L'injecter dans une config de pipeline</li>
  <li v-click>Créer un PR `upstream`</li>
  <li v-click>Actions Actionnent</li>
  <li v-click>Secrets!</li>
  <li v-click>Supprimer le PR</li>
</ul>

---
level: 2
---

# Root Cause pt1: Fork Pull Request Approvals

GitHub > Project > Settings > Actions > General

![Fork PR Approvals](/fork.png)

---
layout: two-cols-header
level: 2
---

# Root Cause pt2: `on: pull_request_target`

::left::

Le pipeline teste le code de la branche de l'attaquant

::right::

Le pipeline s'exécute comme si le code avait déjà été mergé dans la branche (ex: main)

::bottom::

Déjà vu?

PostHog s'est fait avoir de la même façon pour être le Patient0 de SHA1-Hulud 2.0

---
image: gavle.png
layout: image-right
level: 2
---

# Étape 1.2: Attendre?

<ul>
  <li>AquaSecurity détecte l'attaque</li>
  <li>
    AquaSecurity roule tous les secrets
    <ul>
      <li v-click>Tous?</li>
    </ul>
  </li>
  <li>Explications des problèmes de <em>pull_request_target</em></li>
</ul>

<div class="abs-br" style="color: black;">Source: Astérix au Royaume du Milieu</div>

---
layout: two-cols-header
level: 2
---

# Étape 2: ☠️

::left::

- ~17:43 UTC: Réécriture de l'historique git et 83 tags de versions sur 2 actions

```yaml
uses: aquasecurity/trivy-action@v6.6.6
```

- ~20:38 UTC: L'attaque est contenue. Les versions malicieuses sont révoquées


::right::

<V-Click>

C'est aussi pourquoi tous vos outils de sécurité ont soudainement sévi et insisté que vos GitHub Actions soient associés à un commit spécifiquement

</V-Click>

---
level: 3
---

# Un petit nouveau?

GitHub > Project > Settings > Actions > General

![Require actions to be pinned to a full-length commit SHA](/nouveau.png)

---
level: 3
---

# Commit Signing?

- Les commits & tags de Trivy sont signés
- Les commits de TeamPCP ne l'étaient pas
- .: Les règles de `Require Signed Commits` n'étaient pas appliquées

---
level: 2
---

# Étapes suivantes:

3. Collecter, Encrypter & Exfiltrer les secrets du CI
4. Persistence sur les postes de dev
5. CanisterWorm

---
layout: section
level: 1
---

# LiteLLM

## Une 2e attaque gratuite!

---
layout: two-cols
level: 2
---

# Initial Vector

- Scanners Trivy dans le CI
- 5 jours après l'attaque de Trivy

::right::

<V-Click>

# Payload

- 2 Versions malicieuses
- Chacune purgée de PyPI en 40 minutes

</V-Click>

---
level: 2
---

# Payload: `litellm_init.pth`

Fichier de configuration _magique_ Python pour rajouter des path au système

> An executable line in a .pth file is run at every Python startup, regardless of whether a particular module is actually going to be used.

> The primary intended purpose of executable lines is to make the corresponding module(s) importable (load 3rd-party import hooks, adjust PATH etc).

Source: https://docs.python.org/3.15/library/site.html

---
hideInToc: true
image: qr.png
layout: image-right
---

# Sources

- https://www.aquasec.com/blog/trivy-supply-chain-attack-what-you-need-to-know/
- https://www.paloaltonetworks.com/blog/cloud-security/trivy-supply-chain-attack/

---
hideInToc: true
layout: end
class: text-center
---

# Sans plus tarder


<PoweredBySlidev/>
