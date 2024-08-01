1. Create branch from upstream release tag

   ```
   git checkout -b d2iq/release-$UPSTREAM_RELEASE_TAG
   ```

1. Add commits

1. Create release tag

   ```
   git tag -a $RELEASE_TAG
   git push $MESOSPHERE_REMOTE
   ```
1. Create GitHub draft release

   ```
   make REGISTRY=ghcr.io/mesosphere/cluster-api-addon-provider-helm PROD_REGISTRY=$REGISTRY REGISTRY_TAG=$RELEASE_TAG TAG=$RELEASE_TAG make release-manifests
   gh release upload $RELEASE_TAG
   gh release upload $RELEASE_TAG out/*
   ```

1. Build and push container images

   ```
   make REGISTRY=ghcr.io/mesosphere/cluster-api-addon-provider-helm PROD_REGISTRY=$REGISTRY REGISTRY_TAG=$RELEASE_TAG TAG=$RELEASE_TAG make docker-build-all docker-push-all
   ```

1. Publish GitHub release


