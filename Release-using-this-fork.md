1. Create a release branch, e.g. `d2iq/release-vX.Y.Z`.
2. Merge all downstream patches to the branch.
3. Patch the workflows.

   Upstream has a GHA workflow that creates a GH draft release. We patch this workflow so that it takes our repository as an argument.
   We also add a workflow for publishing images to our repository, because upstream image publishing does not use GitHub Actions.

   Note: Since upstream build tooling can change over time, this patch may not apply cleanly.

```diff
diff --git a/.github/workflows/images.yml b/.github/workflows/images.yml
new file mode 100644
index 0000000..b7cbe29
--- /dev/null
+++ b/.github/workflows/images.yml
@@ -0,0 +1,35 @@
+name: publish images
+
+on:
+  push:
+    # Sequence of patterns matched against refs/tags
+    tags:
+    - 'v*' # Push events to matching v*, i.e. v1.0, v20.15.10
+
+permissions:
+  packages: write # Allow to create a package.
+
+jobs:
+  build:
+    name: publish images
+    runs-on: ubuntu-latest
+    steps:
+      - name: Set env
+        run:  echo "RELEASE_TAG=${GITHUB_REF:10}" >> $GITHUB_ENV
+      - name: checkout code
+        uses: actions/checkout@de0fac2e4500dabe0009e67214ff5f5447ce83dd # tag=v6.0.2
+        with:
+          fetch-depth: 0
+      - name: Install go
+        uses: actions/setup-go@7a3fe6cf4cb3a834922a1244abfce67bcef6a0c5 # tag=v6.2.0
+        with:
+          go-version: '^1.24'
+      - name: Login to GitHub Container Registry
+        uses: docker/login-action@c94ce9fb468520275223c153574b00df6fe4bcc9 # tag=v3.7.0
+        with:
+          registry: ghcr.io
+          username: ${{ github.actor }}
+          password: ${{ secrets.GITHUB_TOKEN }}
+      - name: publish images
+        run: |
+          make docker-build-all docker-push-all TAG=${{ env.RELEASE_TAG }} REGISTRY=${{ vars.REGISTRY }}
diff --git a/.github/workflows/release.yml b/.github/workflows/release.yml
index e124609..1516ac6 100644
--- a/.github/workflows/release.yml
+++ b/.github/workflows/release.yml
@@ -26,7 +26,7 @@ jobs:
           go-version: '^1.24'
       - name: generate release artifacts
         run: |
-          make release
+          make release PROD_REGISTRY=${{ vars.REGISTRY }}
       - name: generate release notes
         run: |
           make release-notes

```

1. Finally, create a tag, e.g. `vX.Y.Z-d2iq.W` and push it.