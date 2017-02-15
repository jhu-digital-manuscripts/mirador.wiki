Mirador.Viewer object loads the initial config object from the host HTML page. The `#getManifestsData` function parses the mess and requests the actual IIIF objects.

If a _collectionUri_ is found instead of a _manifestUri_ it will first load the collection, then load all manifests in the collection.