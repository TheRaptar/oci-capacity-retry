# oci-capacity-retry

Scheduled GitHub Actions workflow that keeps trying to launch an Oracle Cloud Always Free
A1.Flex instance (2 OCPU / 12 GB) until capacity is available, then disables itself.
All account-specific values are stored as repository secrets.
