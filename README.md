# hello-service

Demo application repo. Raising an MR here spins up a full ephemeral
environment:

- `dev-mr{N}-layer1` + `dev-mr{N}-layer2` workspaces in Terraform Cloud
- Layer1 (IAM role, platform config) + Layer2 (S3 bucket) deployed on the
  shared dev foundation VPC
- The app code in `app/` is copied into the environment's S3 bucket

Closing/merging the MR destroys everything.

## The demo

1. Branch off main, change `app/index.html` or `version.txt`
2. Open an MR
3. Watch the "Ephemeral MR Environment" workflow
4. TFC shows the two workspaces; AWS shows `kk-dev-mr{N}-app` bucket
   containing your changed files
5. Close the MR — everything vanishes
