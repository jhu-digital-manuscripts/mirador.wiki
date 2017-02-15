Mirador.Viewer (https://github.com/jhu-digital-manuscripts/mirador/blob/master/js/src/viewer.js#L201-L220) object loads the initial config object from the host HTML page. The `#getManifestsData` function parses the mess and requests the actual IIIF objects.

If a _collectionUri_ is found instead of a _manifestUri_ it will first load the collection, then load all manifests in the collection.