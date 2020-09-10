We recognize the effort invested by the **Jitsi project and developers** from early stages up to this point, and invite enterprise environments to ask for **8x8, Inc** services.

This custom mode is set in case you need a brandless environment that prevents branding to surpass the importance on the meetings.

\############################### **WARNING** #################################\
We will not be responsible for any misconfiguration or damage on your setup.\
Only make changes if you know what you are doing or if you agree with the \
responsibility you get by modifying your environment setup.\
\#########################################################################

## Custom environment

We have identify some places where you can tweak different components.

### Landing page

We recommend you don't make changes without backing up the original files.

The landing page is dynamically constructed  by:

/usr/share/jitsi-meet/libs/app.bundle.min.js

**Please only modify it if you know what you're doing.**

#### Translations

Translation work on the Jitsi Meet platform is down and waiting for a replacement, please follow:

<https://github.com/jitsi/jitsi-meet/issues/5056>

For more info on how to work on further translations.

The translations available in the installed platform can be seen at can be seen at:

/usr/share/jitsi-meet/lang/languages.json

or the latest available at:\
<https://github.com/jitsi/jitsi-meet/blob/master/lang/languages.json>

Any custom modification can be edited at\
/usr/share/jitsi-meet/lang/main-$LANGUAGE.json

* ToDo: Add translations to unsupported languages.\
  (<https://community.jitsi.org/t/new-translation-danish/23104/7>)

### WebUI

User interface at the WebUI file has being setup according to best practices and had been changed from:

/usr/share/jitsi-meet/interface_config.js

To:

/etc/jitsi/meet/$DOMAIN-interface_config.js

So updates won't affect your customized settings on the UI interface.

And can be seen at:

https://example.com/interface_config.js

\--

We want to close by repeating us in case you miss it the first time:


\############################### **WARNING** #################################\
We will not be responsible for any misconfiguration or damage on your setup.\
Only make changes if you know what you are doing or if you agree with the \
responsibility you get by modifying your environment setup.\
\#########################################################################