## Login
- [interactive token auth(based on web browser)](https://docs.oracle.com/en-us/iaas/Content/API/SDKDocs/clitoken.htm)
    - `oci session authenticate` then your are prompted to `Enter a region by index or name  `
    - Once Completed browser authentication process
        - Config written to: ~/.oci/config (automatically)
        - check by `oci iam region list --config-file ~/.oci/config --profile DEFAULT --auth security_token`