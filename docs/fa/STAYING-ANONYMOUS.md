<!-- translated from: f81ca09504c4 -->
# ناشناس ماندن هنگام مشارکت

[English](../../STAYING-ANONYMOUS.md)

اگر لازم است هنگام مشارکت در پروژه‌های Net2Share ناشناس بمانید، برای محافظت از هویت خود این مراحل را انجام دهید.

<a id="1-create-a-new-github-account"></a>

## ۱. یک اکانت جدید GitHub بسازید

یک اکانت GitHub فقط برای مشارکت در این پروژه‌ها بسازید. از یک اسم مستعار استفاده کنید، و آن را به هویت واقعی خود وصل نکنید.

<a id="2-generate-a-separate-ssh-key"></a>

## ۲. یک کلید SSH جدا بسازید

برای هویت ناشناس خود یک کلید SSH جدید بسازید:

```bash
ssh-keygen -t ed25519 -C yourpseudonym -f ~/.ssh/id_ed25519_anon
```

بدون `-C`، اسم یوزر شما و اسم کامپیوتر شما در کلید نوشته می‌شود.

این کلید را در [github.com/settings/keys](https://github.com/settings/keys) به اکانت ناشناس خود در GitHub اضافه کنید.

<a id="3-configure-ssh-for-multiple-identities"></a>

## ۳. تنظیم SSH برای چند هویت

برای اینکه هر هویت کلید خودش را داشته باشد، این متن را به فایل `~/.ssh/config` خود اضافه کنید:

```
Host github
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519
  IdentitiesOnly yes

Host anongit
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519_anon
  IdentitiesOnly yes
```

**حتی با این تنظیمات، هنوز دو چیز ممکن است شما را با اکانت واقعی‌تان وارد کند:**

- **اگر خط `IdentitiesOnly yes` نباشد:** SSH در این حالت کلیدهای دیگر `ssh-agent` شما را هم پیشنهاد می‌دهد، و ممکن است اول آن‌ها را پیشنهاد بدهد. GitHub اولین کلیدی را که می‌شناسد قبول می‌کند.
- **اگر در همان فایل یک بخش `Host *` باشد:** کلیدهای آن و کانکشن‌های باز آن (`ControlMaster`) برای `anongit` هم استفاده می‌شوند. خط اول آن بخش را به `Host * !anongit` تغییر دهید.

قبل از اینکه ادامه دهید، هر دو را بررسی کنید. دستور اول باید فقط یک خط نشان دهد، و در آن خط کلید ناشناس شما باشد:

```bash
ssh -G anongit | grep -iE '^(identityfile|controlpath)'
```

در جواب دستور دوم، پیام GitHub باید اسم مستعار شما را بگوید:

```bash
ssh -T git@anongit
```

<a id="4-clone-using-your-anonymous-host-alias"></a>

## ۴. با هاست ناشناس کلون کنید

وقتی یک مخزن را کلون می‌کنید، از هاست ناشناس خود، یعنی anongit، استفاده کنید:

```bash
git clone git@anongit:net2share/dnstm.git
```

از آدرس معمولی استفاده نکنید، یعنی نه این دستور:
```bash
git clone git@github.com:net2share/dnstm.git
```

<a id="already-cloned-a-repository"></a>

### مخزن را از قبل کلون کرده‌اید؟

آدرس remote را تغییر دهید تا از هاست ناشناس شما استفاده کند:

```bash
git remote set-url origin git@anongit:net2share/dnstm.git
```

<a id="5-configure-git-identity-per-repository"></a>

## ۵. در هر مخزن، هویت git را تنظیم کنید

این کار را در هر کلون انجام دهید، **قبل از اولین کامیت.** تا وقتی این کار را نکرده‌اید، اسم و ایمیل تنظیمات سراسری (global) git شما در کامیت‌ها نوشته می‌شود.

```bash
git config user.name "yourpseudonym"
git config user.email "ID+yourpseudonym@users.noreply.github.com"
git config commit.gpgsign false
git config tag.gpgsign false
```

دو دستور آخر امضا کردن را خاموش می‌کنند: کلید واقعی شما در امضا هست.

کامیت منطقهٔ زمانی شما را هم نشان می‌دهد. برای پنهان کردن آن، با `TZ=UTC git commit` کامیت کنید.

قبل از اولین push، نگاه کنید که چه چیزی را منتشر می‌کنید. کامیت‌های خودتان باید فقط اسم مستعار و `+0000` و `N` را نشان دهند:

```bash
git log --format='%an <%ae> | %cn <%ce> | %ad | %G?' origin/HEAD..
```

<a id="6-configure-github-privacy-settings"></a>

## ۶. تنظیمات حریم خصوصی GitHub

در اکانت ناشناس خود به [github.com/settings/emails](https://github.com/settings/emails) بروید و این دو را روشن کنید:

- **«Keep my email addresses private»:** در کارهایی که در سایت GitHub انجام می‌دهید، از ایمیل noreply شما استفاده می‌شود.
- **«Block command line pushes that expose my email»:** جلوی push‌هایی را می‌گیرد که یک آدرس خصوصی همین اکانت در آن‌ها هست. این گزینه آدرس اکانت واقعی شما را نمی‌شناسد.

ایمیل noreply شما در همین صفحه به این شکل نوشته شده است: `ID+username@users.noreply.github.com`

<a id="7-use-a-separate-browser-profile"></a>

## ۷. از یک پروفایل جدا در مرورگر استفاده کنید

فورک کردن مخزن‌ها، باز کردن issue و pull request، و کامنت گذاشتن را در یک پروفایل مرورگر انجام دهید که فقط با اکانت ناشناس وارد آن شده‌اید. دستور `gh` ورود جداگانهٔ خودش را دارد، که ربطی به هاست ناشناس در تنظیمات SSH ندارد. قبل از استفاده از آن، با `gh auth status` بررسی کنید که با کدام اکانت وارد شده است.

<a id="what-this-setup-does"></a>

## این تنظیمات چه کار می‌کند

- در push و pull از طریق هاست ناشناس، فقط از کلید همان هاست استفاده می‌شود.
- در کلونی که مرحلهٔ ۵ را در آن انجام داده‌اید، اسم مستعار شما در کامیت‌ها نوشته می‌شود. کلون‌های دیگر هنوز از اسمی استفاده می‌کنند که در تنظیمات سراسری (global) git شما هست.

این کار مشارکت‌های شما را از اکانت اصلی‌تان در GitHub جدا نگه می‌دارد. ولی آدرس IP شما را از GitHub پنهان نمی‌کند: برای آن، از VPN یا Tor استفاده کنید.
