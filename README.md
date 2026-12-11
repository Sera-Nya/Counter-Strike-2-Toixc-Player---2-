# Counter-Strike 2 消极玩家名单 · CS2 Toxic Player List

|        |                     |
| ------ | ------------------- |
| **中文** | [English](#english) |

## 这是什么 / What is this

记录《反恐精英 2》中消极玩家的仓库。队友做出特别恶心的行为，或者游戏时长超过 500 小时还完全不会玩，都可以提交到这里。

A repository that records toxic players in Counter-Strike 2. If a teammate behaves badly, or has 500+ hours and still cannot play, you can submit them here.

## 提交什么 / What to submit

提交只需要三项：

| 项目 / Item           | 说明 / Description                                           |
| ------------------- | ---------------------------------------------------------- |
| SteamID64           | 17 位数字 ID                                                  |
| 主页链接 / Profile link | `https://steamcommunity.com/profiles/<SteamID64>` 或自定义 URL |
| 服务器 / Server        | **国际服** 或 **国服**                                           |

Only three items are required: the 17-digit SteamID64, the Steam profile link, and the server — **International** or **China (Perfect World)**.

可选补充：行为类型（挂机、故意送、击杀队友、恶意闪光、辱骂、报点、故意掉分）、模式、地图、日期。

Optional: behaviour type (AFK, intentional feeding, team-killing, malicious flashing, verbal abuse, ghosting, deranking), mode, map, date.

## 怎么提交 / How to submit

**方式一：Issue（推荐）** — 点击 [New Issue](../../issues/new)，按下面格式填写：

**Option 1: Issue (recommended)** — click [New Issue](../../issues/new) and fill in this format:

```markdown
### SteamID64
7656119XXXXXXXXXX

### 主页链接 / Profile
https://steamcommunity.com/profiles/7656119XXXXXXXXXX

### 服务器 / Server
国服 / China

### 行为 / Behaviour（可选 optional）
击杀队友 / team-kill

### 描述 / Description（可选 optional）
第 14 回合在出生点用手雷炸死两名队友后退出。
Round 14: killed two teammates with grenades in spawn, then abandoned the match.
```

**方式二：PR** — Fork 仓库，在 `data/players.md` 的表格末尾追加一行，保持列顺序一致；同一玩家再次违规时追加新记录，不要覆盖旧记录。PR 标题格式 `add: <昵称> (<服务器>)`。

**Option 2: PR** — fork the repo, append one row to the table in `data/players.md` keeping the column order, and append a new record (never overwrite) if the same player offends again. PR title: `add: <nickname> (<region>)`.


## 名录格式 / Registry format

| SteamID64         | 主页 / Profile                                                       | 昵称 / Nickname | 服务器 / Server | 行为 / Behaviour | 日期 / Date  | 状态 / Status |
| ----------------- | ------------------------------------------------------------------ | ------------- | ------------ | -------------- | ---------- | ----------- |
| 76561190000000000 | [链接 / link](https://steamcommunity.com/profiles/76561190000000000) | `example`     | 国服 / CN      | 挂机 / AFK       | 2026-12-10 | `confirmed` |

> 上表为格式示例，Steam ID 为占位符。实际数据见 [`data/players.md`](data/players.md)。  
> The table above is a format example with a placeholder Steam ID. Actual data lives in [`data/players.md`](data/players.md).

## 注意 / Notes

- 只收录公开对局中的行为，不收录私人恩怨、队伍内部矛盾
- 疑似作弊请走游戏内举报或 Valve 官方渠道，本仓库不判定外挂

---

- Public matches only; personal grudges and internal team drama are out of scope
- Suspected cheating goes to in-game reporting or Valve's official channels — this repo does not adjudicate cheats

## English

This repository records toxic players in Counter-Strike 2. Submit a player if they behave badly in a match, or if they have 500+ hours and still cannot play the game.

**To submit:** open an [Issue](../../issues/new) using the template above, or fork the repo and append a row to `data/players.md` in a pull request. Each submission only needs three things: the 17-digit SteamID64, the Steam profile link, and the server (**International** or **China / Perfect World**). Behaviour type, mode, map, and date are optional.

**What happens next:** your entry is labelled `pending-review`, triaged within 7 days to confirm the SteamID matches the profile link and the server is stated, then merged into `data/players.md` with status `confirmed`. If the recorded player objects, the status becomes `disputed` and the entry is annotated.

**Not accepted:** suspected cheating (use Valve's official channels), beginners under 500 hours, personal grudges, and any real-world identifying information.
