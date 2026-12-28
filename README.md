# plugin-start

The command `charly start` runs a stopped deployment again, with the disk it had.

```console
$ charly start web
```

`web` is the name of a deployment in the project's `charly.yml`, such as a pod or a virtual machine. For a deployment that is
written inside another one, put the outer name first: `charly start lab.db` starts `db` inside `lab`.

It is for a deployment that exists. To create `web` for the first time, use `charly deploy add web`.

The command waits until the deployment runs, then ends with exit code 0 and prints nothing. If the deployment cannot be
started, the command says why and ends with exit code 1.

If another charly command is changing the same deployment, `charly start` changes nothing and ends with an error that names
the other command's process. Wait until that one has ended, and run `charly start` again.

## Develop

This repository is a plugin: the program that charly runs for this one command.

```sh
go test ./params -update      # after a change in schema/: writes params/cue_types_gen.go, which is committed with it
go vet ./... && golangci-lint run ./... && go test -race -count=1 ./...
```

The tests start the plugin as a program of its own. Go does not notice when that program has changed, and would show the
result of an earlier run; `-count=1` makes it run them every time.
