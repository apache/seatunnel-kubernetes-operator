# SeaTunnel Kubernetes Operator documentation

In `seatunnel-website`, register `kubernetes-operator` as the Docusaurus docs plugin ID and route base path.

| Source in this repository | Destination in `seatunnel-website` |
| --- | --- |
| `docs/en/` | `kubernetes-operator/en/` |
| `docs/zh/` | `i18n/zh-CN/docusaurus-plugin-content-docs-kubernetes-operator/current/` |
| `docs/images/` | `kubernetes-operator/images/` and `i18n/zh-CN/docusaurus-plugin-content-docs-kubernetes-operator/images/` |

Use matching relative paths for English and Chinese pages. Shared images stay beside each locale's content directory, so relative image links work in both repositories.
