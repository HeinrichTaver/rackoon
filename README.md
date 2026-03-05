# Rackoon, your non-LLM Virtual Assistant

Rackoon is a Virtual Assitant that learns through use. It's also a hobby-research project, with no intention of ever leaving its experimental phase.

With Rackoon you'll have your own [kit](https://a-z-animals.com/animals/raccoon/raccoon-facts/baby-raccoons-facts-and-pictures/#h-1-a-baby-raccoon-is-called-a-kit).
You'll nurture it, teaching it how to help you with mundane desktop tasks.
The idea is that by training it on how to do what you need to be done, at least on a operating system level, exactly as you want it to be done, you'll avoid LLM hallucinations eating your hard-drive or leaking data.
Also, by clever algorithm design, instead of brute-forcing by GPU, any computer will be able to run it.

It'll have basic grammar processing (action, subject, especification), so you'll use it through natural language.
As time goes own, and it builds its "thinking database", it'll hopefully be able to infer new actions without too much guidance.


## ✍🏻 Draft

This is an extremely bare-bones idea of what I expect dealing with Rackoon to be.

```term
rackoon:> Update packages on my operating system
rackoon:! I don't know how to update packages on your operating system
rackoon:! Please, input the command I should run
rackoon:> sudo apt update && sudo apt upgrade
rackoon:! Do I need to do anything else?
rackoon:> flatpak update
rackoon:! Do I need to do anything else?
rackoon:> pipx upgrade-all
rackoon:! Do I need to do anything else?
rackoon:> No
rackoon:! Performing operating system packages update...
rackoon:! Done
```


## 🛠️ Tech Stack

- [Racket](https://www.racket-lang.org)


##  🚀 Quick Start

```sh
git clone https://github.com/HeinrichTaver/rackoon.git
cd rackoon
```


## ⚖️ Licensing

[MIT License](https://spdx.org/licenses/MIT.html), see `LICENSE`
