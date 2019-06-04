1. The add-on does nothing how do I use it?
   - The add-on only runs when a valid `winmail.dat` file is detected as an attachment. No user interaction is required to convert these files.
2. I can't open one specific email
   - There are known issues with decoding some files, this potentially is caused by an empty UID's in calendar files however further investigation is required. Manually decoding with another tool such as [tnef](https://linux.die.net/man/1/tnef) available on linux or on windows through [Cygwin](https://cygwin.com)
3. Are there any known incomparable plugins?
   - Lookout is known to be incompatable with Thunderbird [conversations](https://addons.thunderbird.net/en-US/thunderbird/addon/gmail-conversation-view/)