# Disable Keyboard 'Suspend' Key

So, I've been using [the Logi MK270 wireless keyboard/mouse combo](https://www.amazon.com/Logitech-MK270-Wireless-Keyboard-Mouse/dp/B079JLY5M5/) lately, it makes it pretty dang easy to swap back and forth between my work laptop and my homelab desktop. (Just move the one dongle, and you're good to go.)

However, having kids on my lap while working quickly exposed a HUGE flaw (IMHO) in this keyboard: there's a "Suspend" key located in the center top row, which when pressed will immediately do what you'd expect - put the computer to sleep.

Cue the sad trombone.

I've hit this key myself accidentally a few times, and my young child has also managed to press it while reaching for a toy on my desk. I have no idea why anyone would desire a specialized key just for suspending the computer, but I'll move on.

The obvious answer is to disable that key, and [this SO post](https://askubuntu.com/a/1245590) details just how to do it using `xmodmap`:

> **How do I disable the sleep button on my keyboard?**
> 
> I have a "power button" on my keyboard that enables standby or hibernate. I can't find the mapping of this key anywhere in "sytem settings>Keyboard", "system>power management", "compiz config> or similar (where I could find it before unity). How can I disable (not remap) this button?
> 
> I do not want to disable hibernate/sleep altogether, it's simply this key that gets pressed a lot by accident and it's getting quite annoying.
> 
> https://askubuntu.com/questions/115333/how-do-i-disable-the-sleep-button-on-my-keyboard

First I tried the `gsettings` route detailed in the accepted/top answer:

```bash
gsettings set org.gnome.settings-daemon.plugins.power button-suspend "nothing"
```

But this yields `No such key "button-suspend"` for every listed command.

The [next answer][1] shows us how to disable the key mapping using `xmodmap`.

First we look up the key code for the sleep command:

```bash
xmodmap -pk | grep -i sleep
```

In my case, I get keycode `150`.

Next we comment out the line for keycode `150` in `/usr/share/X11/xkb/keycodes/evdev`

```bash
sudo vim /usr/share/X11/xkb/keycodes/evdev
```

Then find the line for keycode `150` and comment it out:

```bash
// <I150> = 150;   // #define KEY_SLEEP  
```

I did a system restart to lock in this change, and walla! No more accidental suspends!

-----------

This is the first time I've ever heard of `xmodmap`, so I added [this LinuxVault page to my reading list](2) for future reference.

[1]: https://askubuntu.com/a/1245590
[2]: https://www.thelinuxvault.net/blog/how-to-remap-keys-with-xmodmap/