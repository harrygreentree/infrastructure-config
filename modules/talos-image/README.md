# talos-image

Builds a Talos image with system extensions using Image Factory.

## Usage

```hcl
module "image" {
  source = "path/to/modules/talos-image"

  talos_version = "v1.14.9"
  extensions    = ["siderolabs/intel-ucode", "siderolabs/tailscale"]
}
```

<!-- BEGIN TF_DOCS -->
## Providers

No providers.

## Inputs

No inputs.

## Outputs

No outputs.
<!-- END TF_DOCS -->
