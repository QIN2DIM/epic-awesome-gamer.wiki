<div align="center">
    <h1> EPIC Awesome Gamer</h1>
    <p>🍷 Gracefully claim weekly free games and monthly content from Epic Store.</p>
    <img src="https://img.shields.io/static/v1?message=reference&color=blue&style=for-the-badge&logo=micropython&label=python">
    <img src="https://img.shields.io/github/license/QIN2DIM/epic-awesome-gamer?style=for-the-badge">
    <a href="https://hub.docker.com/r/ech0sec/awesome-epic"><img src="https://img.shields.io/docker/pulls/ech0sec/awesome-epic?color=green&style=for-the-badge"></a>
	<a href=""><img src="https://img.shields.io/github/workflow/status/QIN2DIM/epic-awesome-gamer/scaffold_claim?style=for-the-badge"></a>
	<br>
    <a href="https://github.com/QIN2DIM/epic-awesome-gamer/"><img src="https://img.shields.io/github/stars/QIN2DIM/epic-awesome-gamer?style=social"></a>
	<a href="https://t.me/+tJrSQ0_0ujkwZmZh"><img src="https://img.shields.io/static/v1?style=social&logo=telegram&label=chat&message=studio" ></a>
	<br>
	<br>
</div>

## Introduction

**Epic Awesome Gamer** helps players to claim Epic free games gracefully.

Using **Epic Awesome Gamer**, you can achieve the following requirements.

- `get`: Empty the game store and get all resident free games with free DLC.
- `claim`: Pick up free games of the week and their free DLC.
- `unreal`: Empty the Unreal Store of resident free resources and claim the free content of the month.
- `deploy`: Deploy system timed tasks.

### Features

| Demand               | Support |
| :------------------- | :------ |
| Game Claimer         | ✅       |
| DLC Claimer          | ✅       |
| Unreal Claimer       | ✅       |
| hCaptcha Solver      | ✅       |
| Docker CI            | ✅       |
| Object Storage       | ✅       |
| Multi User           | ✅       |
| Message Pusher       | ✅       |
| Data Desensitization | ✅       |
| Context Scheduler    | ✅       |
| Rolling Upgrade      | 🚧       |
| ...                  |         |

## Competence

### hCaptcha challenger

Unlike excellent projects such as [Revadike/epicgames-freebies-claimer](Revadike/epicgames-freebies-claimer) , [claabs/epicgames-freegames-node]( claabs/epicgames-freegames-node), which address the same problem, we use an open neural network model (ONNX Model) with excellent performance to tackle the human-machine challenge head-on, rather than bypassing it.

In other words, this project has an extremely powerful **hCaptcha solver built-in**, and you do not need any third-party 2captcha services.

It is no exaggeration to say that "Epic Awesome Gamer" is currently the only open source project on GitHub that can stably pass the human-machine challenge, and you can deploy it in production environments with confidence.

### Stable Drive and Low Concurrency Technology Model

This project uses the Undetected ChromeDriver + synergy technology route to reduce system power consumption using a pure interface when necessary, and to execute jobs using a highly anonymous browser driver that "mimics human behavior" while the task is running. In other words, "Epic Awesome Gamer" is both stable and agile.

Usually, we can automate all the task review work in 5s, while other projects usually take several minutes or even require your manual intervention.

## Disclaimer

(a) The project is open source and free for study and research purposes only, and any entity is prohibited from using the project and its branches to provide any form of paid proxy services.

(b) Please follow the [GNU General Public License v3.0 license](https://github.com/QIN2DIM/epic-awesome-gamer/blob/main/LICENSE) for secondary development.