# Configuration

Supported protocols:
- `imap` &mdash; Use IMAP [default]
- `legacy-imap` &mdash; Use the php imap module instead
- `pop3` &mdash; Use POP3
- `nntp` &mdash; Use NNTP

The following encryption methods are supported:
- `false` &mdash; Disable encryption 
- `ssl` &mdash; Use SSL
- `tls` &mdash; Use TLS
- `starttls` &mdash; Use STARTTLS (alias TLS) (legacy only)
- `notls` &mdash; Use NoTLS (legacy only)

Detailed [config/imap.php](https://github.com/Webklex/php-imap/blob/master/src/config/imap.php) configuration:
 - `default` &mdash; used default account. It will be used as default for any missing account parameters. If however the default account is missing a parameter the package default will be used. Set to `false` to disable this functionality.
 - `accounts` &mdash; all available accounts
   - `default` &mdash; The account identifier (in this case `default` but could also be `fooBar` etc).
     - `host` &mdash; imap host
     - `port` &mdash; imap port
     - `encryption` &mdash; desired encryption method
     - `validate_cert` &mdash; decide weather you want to verify the certificate or not
     - `username` &mdash; imap account username
     - `password` &mdash; imap account password
     - `authentication` &mdash; imap authentication method. Use `oauth` to use oAuth for Google, etc.
 - `date_format` &mdash; The default date format is used to convert any given Carbon::class object into a valid date string. (`d-M-Y`, `d-M-y`, `d M y`)
 - `options` &mdash; additional fetch options
   - `delimiter` &mdash; you can use any supported char such as ".", "/", etc
   - `fetch_body` &mdash; If set to `false` all messages will be fetched without the body and any potential attachments
   - `fetch_flags` &mdash;  If set to `false` all messages will be fetched without any flags
   - `message_key` &mdash; Message key identifier option
   - `fetch_order` &mdash; Message fetch order
   - `open` &mdash; special configuration for imap_open()
     - `DISABLE_AUTHENTICATOR` &mdash; disable authentication properties.
   - `decoder` &mdash; Currently only the message and attachment decoder can be set
   - `events` &mdash; Default [event handling](#events) config
   - `masks` &mdash; Default [masking](#masking) config
     - `message` &mdash; Default message mask
     - `attachment` &mdash; Default attachment mask
