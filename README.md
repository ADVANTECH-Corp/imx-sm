# Advantech i.MX System Manager

This repository carries Advantech i.MX System Manager release branches.

## Branches

| Branch | Description |
| --- | --- |
| `master` | This README only |
| `<branch>-<soc>-<machine>` | Machine-specific source branch created from an NXP release tag |

## Origin

| Item | Value |
| --- | --- |
| Upstream | https://github.com/nxp-imx/imx-sm |
| Advantech repository | https://github.com/ADVANTECH-Corp/imx-sm |

## Imported branches

| NXP tag | Advantech branch |
| --- | --- |
| `lf-6.18.37-2.1.0` | `lf-6.18.37-2.1.0-imx952-aom2521a1` |
| `lf-6.18.20-2.0.0` | `lf-6.18.20-2.0.0-imx952-aom2521a1` |

## Release branch SOP

Create every machine branch directly from its NXP release tag. The branch
naming convention is `<branch>-<soc>-<machine>`.

Example: import NXP `lf-6.18.37-2.1.0` for the i.MX952 AOM-2522.

```bash
cd imx-sm

git remote add adv https://github.com/ADVANTECH-Corp/imx-sm

git branch lf-6.18.37-2.1.0-imx952-aom2522 lf-6.18.37-2.1.0

git push --set-upstream adv lf-6.18.37-2.1.0-imx952-aom2522
```

## Contributing

Follow this repository's commit-message convention. One commit covers one
topic.

## License

Each release branch retains the applicable NXP source license. See
`LICENSE.txt` in that branch.
