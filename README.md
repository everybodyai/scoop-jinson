# scoop-jinson

[Scoop](https://scoop.sh) bucket for [Jinson](https://jinson.everybodyai.dev), an assistant for your desktop. You talk with
the AI you choose, by voice or by typing, and it uses your screen, mouse, files and apps only as far as you allow.

> [!CAUTION]
> **Jinson can do harm, and you use it entirely at your own risk.** It lets an AI act on your computer. Read the
> [disclaimer](https://github.com/everybodyai/jinson/blob/main/DISCLAIMER.md) before you install it.

> [!WARNING]
> **This is an alpha, and Jinson for Windows has not been tested on a real PC.** It may not start or may not work as
> described, and its permissions and stop keys may fail.

## Install

```pwsh
scoop bucket add jinson https://github.com/everybodyai/scoop-jinson
scoop install jinson/jinson
```

Then start **Jinson** from the Start menu, or with `jinson` in a terminal. It needs 64-bit Windows 10 (1809) or newer, on an
Intel or AMD processor. On the first start it downloads about 460 MB to hear and speak with.

The programs are not signed, so Windows may warn you the first time.

## Update and remove

Switch Jinson off and close its window first.

```pwsh
scoop update jinson
scoop uninstall jinson
```

Your settings stay in both cases.

Something doesn't work? [Open an issue](https://github.com/everybodyai/jinson/issues/new/choose). Issues are public: leave out
names, keys and anything private.
