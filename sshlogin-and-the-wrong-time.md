> See also issue [#2](../issues/#2)

# What to do when the time is off

Usually your systems you want to login should be synchronized with NTP, right?

But what if this does not work?  The system reboots, the system clock is way off and `ntp` does not jump the time for some reason?

Then the time is way off to the time normal and your TOTP codes from your phone will not work.

This is why `sshlogin.sh` prints a timestamp (now with timezone also).  To get a valid TOTP you need to set your time to the time of the system.

## Android

Sadly Google Authenticator has no way to adjust the time of a single entry, hence you have to change the global time on your phone.

- Do the `ssh` to the system
- See the prompt:
  - UTC example: `tino@system.example.com 20201029-035949+0000 auth: `
  - MET example: `tino@acer 20201029-050144+0100 auth: `
- Change the time on your phone
  - Note that changing the time on the phone becomes more and more difficulty these days!
  - See https://www.wikihow.com/Change-Date-and-Time-on-an-Android-Phone
- Now re-open Google Authenticator app
  - This means:  Be sure to stopp the application first before you open it.
  - If you do not know how to do this, reboot your phone.
- All codes but the one for the machine with the time off are now not usable
  - Use the code
- **Now reset the time settings of your phone again!**
- Fix the time on the target system

## iPhone

> Sorry, I do not own an iPhone, so I cannot help here
