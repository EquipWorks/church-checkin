<p align="center">
  <a href="https://equipworks.org">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/EquipWorks/.github/main/banners/church-checkin-dark.webp">
      <img src="https://raw.githubusercontent.com/EquipWorks/.github/main/banners/church-checkin-light.webp" width="100%" alt="Open-source church check-in, an EquipWorks project">
    </picture>
  </a>
</p>

# Open-source church check-in

<p align="center">
  <a href="https://demo.church4christ.org/en/sandbox"><b>Live demo</b></a> ·
  <a href="https://github.com/EquipWorks/church4christ">Church4Christ</a> ·
  <a href="https://github.com/EquipWorks/church4christ/blob/v1.9.4/docs/setup.md">Setup guide</a> ·
  <a href="#中文简介">中文简介</a> ·
  <a href="https://equipworks.org">EquipWorks</a>
</p>

[![Release](https://img.shields.io/badge/release-v1.9.4-317c67?labelColor=143c35)](https://github.com/EquipWorks/church4christ/releases/tag/v1.9.4)
[![License: GPL v3](https://img.shields.io/badge/license-GPL--3.0-317c67?labelColor=143c35)](LICENSE)
[![13 languages](https://img.shields.io/badge/languages-13-317c67?labelColor=143c35)](https://github.com/EquipWorks/church4christ/blob/v1.9.4/docs/i18n.md)
[![Runs on Cloudflare Workers](https://img.shields.io/badge/runs%20on-Cloudflare%20Workers-416889?labelColor=143c35)](https://workers.cloudflare.com/)

**A kids check-in kiosk for your church. Parents check children in on a tablet, and your children's ministry team sees who checked in today. Your church chooses whether to record pickup with codes.**

This repository is the **Children Check-in** edition of [Church4Christ](https://github.com/EquipWorks/church4christ), an open-source
church management system and website. It contains no separate code: the quick start below
installs Church4Christ v1.9.4 with only the Children Check-in features switched on (People & Households, Children Check-in).
Everything else stays off until you turn it on.

## What you get

- **Self-serve kiosk on any tablet browser.** A parent searches by a child's name or their own phone number, taps the children they are dropping off, and checks in.
- **Pickup codes instead of badge printers.** By default, families get a 4-character code on screen. Siblings checked in together share one code. The kiosk asks for it at checkout.
- **Or check-in only.** If your church does not record pickup, choose **Check-in only** under **Children → Kiosk → Pickup**. Families then get no code, no checkout is recorded, and the website does not check who collects a child. With several open campuses, only a super administrator can choose this.
- **A roster of today's check-ins.** The Today tab lists every check-in of the day. If you record pickup, it also shows codes and checkout times, with one-click staff checkout when a parent has lost the code.
- **Real numbers.** The dashboard shows this week's count, a 4-week average, distinct children this month, and a 12-week attendance chart.
- **Your classes, your schedule.** Add a class or service, optionally tied to a weekday; retiring one removes it from the kiosk and keeps its history.
- **Lost tablet? Regenerate the link.** The kiosk runs from a private URL; regenerating it shuts the old device out immediately.
- **Families come from People & Households.** Every child recorded under a household can check in; CSV import brings your existing family list in.
- **13 interface languages**, including English and Chinese; each church picks the ones it offers.

## Screenshots

![The kiosk: a parent finds their household by a child's name or a phone number](https://raw.githubusercontent.com/EquipWorks/church4christ/v1.9.4/docs/images/public/kiosk-search.png)

![The pickup code shown right after check-in](https://raw.githubusercontent.com/EquipWorks/church4christ/v1.9.4/docs/images/public/kiosk-code.png)

![Children's ministry dashboard with the 12-week attendance chart](https://raw.githubusercontent.com/EquipWorks/church4christ/v1.9.4/docs/images/admin/children-dashboard.png)

![Today's check-ins, here with pickup codes and staff checkout](https://raw.githubusercontent.com/EquipWorks/church4christ/v1.9.4/docs/images/admin/children-today.png)

## Try the live demo

Open the [public sandbox](https://demo.church4christ.org/en/sandbox). Choose **Administrator**, then open **Children** in the admin menu. The **Kiosk** tab shows the link and QR code for the tablet view. All data is fictional and resets every night.

## Quick start

You need [Git](https://git-scm.com/) and [Node.js](https://nodejs.org/) 26.14.0 or newer.
These commands work in macOS and Linux terminals and in Windows PowerShell.

```bash
git clone --depth 1 --branch v1.9.4 https://github.com/EquipWorks/church4christ.git my-church
cd my-church
npm ci
npm run onboard -- --preset checkin
```

`npm run onboard` opens a local form in your browser for your church's name, colors, logo,
and first administrator, with the Children Check-in features already checked. Save the form, press
Ctrl+C in the terminal, then apply it and start the site:

```bash
node scripts/setup/index.mjs --preferences .church/preferences.json --yes --dry-run
node scripts/setup/index.mjs --preferences .church/preferences.json --yes
npm run dev
```

Prefer the terminal only? Run `npm run setup -- --mode local --preset checkin`
instead of the form and answer the prompts.

Open the address the installer prints (usually `http://localhost:4321`). On your own
computer, `npm run dev` signs you in automatically as the first administrator, because setup
writes that email as `AUTH_DEV_BYPASS_EMAIL` in `.dev.vars`. To test the real sign-in, remove
that line, restart, and request a link: it prints to the terminal instead of being emailed.

## Good to know

- There is no label printing. If you record pickup, the code is shown on screen.
- With **Check-in only**, the Today tab shows who was checked in, not who is in the room now.
- Only children recorded in a household check in. Adult service headcounts come from the separate Service Attendance feature, which uses the service types from Volunteer Scheduling; turn both on later in **Settings → Modules** if you want combined adult and child totals.

## Grow into the full system

This is the complete Church4Christ codebase with a focused starting point. When you are
ready, an administrator can turn on more features (sermons, events, volunteers, groups,
check-in, and more) in **Settings → Modules**, without reinstalling. Upgrades follow the
main repository's [upgrade guide](https://github.com/EquipWorks/church4christ/blob/v1.9.4/docs/upgrade.md).

## Learn more

- [Children's check-in](https://github.com/EquipWorks/church4christ/blob/v1.9.4/docs/features/children-checkin.md)
- [People & households](https://github.com/EquipWorks/church4christ/blob/v1.9.4/docs/features/people-households.md)
- [Service attendance (optional add-on)](https://github.com/EquipWorks/church4christ/blob/v1.9.4/docs/features/service-attendance.md)
- [Putting it online with Cloudflare](https://github.com/EquipWorks/church4christ/blob/v1.9.4/docs/setup.md)

## 中文简介

### 开源教会儿童报到系统

家长在平板上为孩子签到，儿童事工同工可以看到今天有谁签到。教会可以选择是否用接送码登记接送。

- 自助签到台：任何平板浏览器都能用，按孩子姓名或家长电话查找家庭。
- 接送码取代打印标签：默认发放 4 位接送码，一起签到的兄弟姐妹共用一个，签退时在签到台上输入。
- 也可以在「儿童事工 → 签到台 → 接送登记」里选择「仅登记签到」：不发接送码，也不登记签退，网站不核对由谁接走孩子。如有多个开放的堂点，只有超级管理员可以选择。
- 今日签到名单：同工可以看到当天的每一次签到。如果登记接送，名单还会显示接送码和签退时间；家长遗失接送码时，同工可以直接办理签退。
- 仪表板显示本周签到次数、近四周平均、本月签到儿童数，以及 12 周出席图表。
- 可自行添加班级或崇拜，并可指定星期几；停用后不再出现在签到台，历史记录仍会保留。
- 平板丢失可一键重新生成签到链接，旧设备立即失效。
- 家庭资料来自「会友与家庭」，可用 CSV 导入现有名单。
- 支持 13 种界面语言（含中英文），教会自选要开启的语言。

#### 使用前请了解

- 不提供标签打印。如果登记接送，接送码显示在屏幕上。
- 选择「仅登记签到」时，今日签到名单只显示谁已签到，不显示现在谁在教室里。
- 只有登记在家庭里的孩子才能签到。成人出席人数来自另外的「崇拜出席」功能，它使用「服事排班」里的崇拜类型；如需合计成人与儿童人数，可以之后在「设置 → 功能模块」里开启这两项。

本仓库是 [Church4Christ](https://github.com/EquipWorks/church4christ) 的单一功能版本，不包含另外的代码。按上面的快速开始安装后，
得到的是完整的 Church4Christ v1.9.4，只预先开启了这一组功能；以后可以在「设置 → 功能模块」里开启更多功能。

在自己的电脑上运行 `npm run dev` 时，网站会自动以首位管理员的身份登录，因为安装程序已把该邮箱写入 `.dev.vars` 的 `AUTH_DEV_BYPASS_EMAIL`。
要测试真正的登录，请删除这一行、重新启动并申请登录链接；链接会显示在终端里，不会寄出邮件。

Church4Christ 是 [EquipWorks](https://equipworks.org/cn) 的项目。EquipWorks 是一个以 AI 为原生开发方式的基督教技术事工，目前仍处于组织筹建阶段。

## Contributing

All the code lives in the main repository. Please open [issues and questions](https://github.com/EquipWorks/church4christ/issues)
there, and read its [contributing guide](https://github.com/EquipWorks/church4christ/blob/main/CONTRIBUTING.md) before you send a
pull request.

## Security

Please report a security problem privately, through
[GitHub's private report form](https://github.com/EquipWorks/church4christ/security/advisories/new), not in a public issue.

## License

[GNU GPL v3](LICENSE), the same license as Church4Christ.

## About EquipWorks

Church4Christ and its editions are a project of [EquipWorks](https://equipworks.org), an
AI-native Christian technology ministry that equips churches, Christian ministries, and
individuals with free and open-source technology to serve God’s Kingdom. EquipWorks is in its
organizational formation stage.

[All projects](https://equipworks.org/portfolio) · [How we work](https://equipworks.org/how-we-work) · [Get involved](https://equipworks.org/get-involved)
