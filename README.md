# STA5077Z lectures

Start R from the lectures directory inside the STA5077Z container. Choose a topic and run

```r
topic <- "pca"
projr::projr_build_plan("dev", pipeline = topic, fetch = FALSE)
projr::projr_build_dev(project = getwd(), pipeline = topic, fetch = FALSE)
projr::projr_path_get_dir(paste0("docs-", topic), staged = TRUE, create = FALSE)
```

| Pipeline | Documents |
| --- | --- |
| pca (development default) | Slides and practical with the Mali and turtle data from DataTidy23RodoHonsMult |
| mds | Slides, practical questions and worked solutions |
| isomap | Slides and the second version of the demonstration |
| som | Slides and wine demonstration |
| autoencoders | Slides |
| mnist | Optional Python-backed training demonstration |

[_projr.yml](_projr.yml) selects the [pipelines](.projr/config/pipelines.yml) and [directory definitions](.projr/config/directories.yml). Development builds retain the other topics under .projr/staging. The raw-data archive contains the precomputed PCA result, photograph and SOM illustrations. The separate MNIST example needs TensorFlow and downloads training data on first use.

The MNIST example uses `.renv-local/r-keras/bin/python` under the workspace root. To recreate it, use Python 3.12 and install the packages in [requirements-mnist.txt](requirements-mnist.txt).

## Restore and publish

In a fresh checkout of a release tag, restore the R library with `renvvv restore` from the lectures directory. Then run the following in R to retrieve the inputs for that version.

```r
projr::projr_restore(label = "raw-data", destination = "teaching")
```

A production build runs PCA, MDS, ISOMAP, SOM and autoencoders in order. It publishes the six raw files and ten HTML documents to the public GitHub release for the build tag. The optional MNIST training example runs separately. Use a development build for local previews.

```r
projr::projr_build_patch(project = getwd(), msg = "Update STA5077Z lectures and practicals")
```
