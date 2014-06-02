Vmail needs to know your Gmail account mailbox names for certain operations. If you have a non English Gmail account, you need to define a `mailbox_aliases` setting in your `.vmailrc`. For example if your Gmail account was German, you would need to add the following to your `.vmailrc`:

```
mailbox_aliases:
  all: Alle Nachrichten
  drafts: Entwürfe
  sent: Gesendet
  starred: Markiert
  trash: Papierkorb
  important: Wichtig
```

As of now Vmail needs atleast the `sent` and `trash` aliases to correctly point to the name of the respective Gmail mailboxes. The rest can be skipped.

#### English(UK)

English(UK) gmail accounts use `Bin` instead of `Trash`. Thus the corresponding Vmail accounts would need to define an alias for `trash`.

```
mailbox_aliases:
  trash: Bin
```

**Note:** Mailbox names are case sensitive.
