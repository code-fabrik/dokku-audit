# dokku-audit

Dokku plugin that logs every dokku command to syslog with the tag `dokku-audit`, so it ends up in the systemd journal:

```
dokku-audit: user=dokku key=lukas from=213.55.218.141 cmd=config:set innostrom-prod SMTP_PASSWORD=[redacted]
```

- `user`: `dokku` over `ssh dokku@host`, the login user for commands run on the server
- `key`: the key name given to `dokku ssh-keys:add`; `default` for commands run on the server
- `from`: client IP from `SSH_CLIENT`, `local` without one
- `cmd`: the command, with everything after an `=` in an argument cut, and the secrets of `registry:login`, `git:auth`, `*:backup-auth` and `*:backup-set-encryption` removed. Other arguments are logged as they are, so a secret passed to e.g. `run` ends up in the log.

It hooks into dokku's `user-auth` trigger and never blocks a command.

## Install

```
sudo dokku plugin:install https://github.com/code-fabrik/dokku-audit.git --name audit
```

Update with `sudo dokku plugin:update audit`.

## Test

```
test/user-auth-test
```
