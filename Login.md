## [interactive token auth](https://docs.oracle.com/en-us/iaas/Content/API/SDKDocs/clitoken.htm)
- `oci session authenticate` based on web browser
- Once Completed browser authentication process
    - Config written to: ~/.oci/config (automatically)
    - check by `oci iam region list --config-file ~/.oci/config --profile DEFAULT --auth security_token`