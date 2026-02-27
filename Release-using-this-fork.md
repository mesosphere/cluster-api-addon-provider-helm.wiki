1. Create a release branch, e.g. `d2iq/release-vX.Y.Z`.
2. Merge all downstream patches to the branch
3. Patch the release workflow.

   Upstream has a GHA workflow that creates a GH draft release. It does not publish images in this workflow. To do that, we patch the workflow.

   1. Give `secrets.GITHUB_TOKEN` permission to write packages to GHCR.
   1. Add a step to login to GHCR using the docker client.
   1. Add a step that runs the make targets that build and push images, using our registry and release tag.
   1. Run the make target that publishes a release, using our registry.

   Example patch. Note: Since upstream build tooling can change over time, this patch may not apply cleanly.

```diff
diff --git a/.github/workflows/release.yml b/.github/workflows/release.yml
index e124609..7028d27 100644
--- a/.github/workflows/release.yml
+++ b/.github/workflows/release.yml
@@ -8,12 +8,19 @@ on:

 permissions:
   contents: write # Allow to create a release.
+  packages: write # Allow to create a package.

 jobs:
   build:
     name: create draft release
     runs-on: ubuntu-latest
     steps:
+      - name: Login to GitHub Container Registry
+        uses: docker/login-action@c94ce9fb468520275223c153574b00df6fe4bcc9 # tag=v3.7.0
+        with:
+          registry: ghcr.io
+          username: ${{ github.actor }}
+          password: ${{ secrets.GITHUB_TOKEN }}
       - name: Set env
         run:  echo "RELEASE_TAG=${GITHUB_REF:10}" >> $GITHUB_ENV
       - name: checkout code
@@ -24,9 +31,12 @@ jobs:
         uses: actions/setup-go@7a3fe6cf4cb3a834922a1244abfce67bcef6a0c5 # tag=v6.2.0
         with:
           go-version: '^1.24'
+      - name: publish image
+        run: |
+          make docker-build-all docker-push-all TAG=${{ env.RELEASE_TAG }} REGISTRY=${{ vars.REGISTRY }}
       - name: generate release artifacts
         run: |
-          make release
+          make release PROD_REGISTRY=${{ vars.REGISTRY }}
       - name: generate release notes
         run: |
           make release-notes
```

1. Finally, create a tag, e.g. `vX.Y.Z-d2iq.W` and push it.