# STA5077Z lectures

Start R from the lectures directory inside the STA5077Z container.
Choose a topic and run

    topic <- "pca"
    projr::projr_build_plan("dev", pipeline = topic, fetch = FALSE)
    projr::projr_build_dev(project = getwd(), pipeline = topic, fetch = FALSE)
    projr::projr_path_get_dir(paste0("docs-", topic), staged = TRUE, create = FALSE)

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr>
<th>Pipeline</th>
<th>Documents</th>
</tr>
</thead>
<tbody>
<tr>
<td>pca (development default)</td>
<td>Slides and practical with the Mali and turtle data from
DataTidy23RodoHonsMult</td>
</tr>
<tr>
<td>mds</td>
<td>Slides, practical questions and worked solutions</td>
</tr>
<tr>
<td>isomap</td>
<td>Slides and the second version of the demonstration</td>
</tr>
<tr>
<td>som</td>
<td>Slides and wine demonstration</td>
</tr>
<tr>
<td>autoencoders</td>
<td>Slides</td>
</tr>
<tr>
<td>mnist</td>
<td>Optional Python-backed training demonstration</td>
</tr>
</tbody>
</table>

[\_projr.yml](_projr.yml) selects the
[pipelines](.projr/config/pipelines.yml) and [directory
definitions](.projr/config/directories.yml). Development builds retain
the other topics under .projr/staging. The raw-data archive contains the
precomputed PCA result, photograph and SOM illustrations. The separate
MNIST example needs TensorFlow and downloads training data on first use.

The MNIST example uses `.renv-local/r-keras/bin/python` under the
workspace root. To recreate it, use Python 3.12 and install the packages
in [requirements-mnist.txt](requirements-mnist.txt).

## Restore and publish

In a fresh checkout of a release tag, restore the R library with
`renvvv restore` from the lectures directory. Then run the following in
R to retrieve the inputs for that version.

    projr::projr_restore(label = "raw-data", destination = "teaching")

A production build runs PCA, MDS, ISOMAP, SOM and autoencoders in order.
It publishes the six raw files and ten HTML documents to the public
GitHub release for the build tag. The optional MNIST training example
runs separately. Use a development build for local previews.

    projr::projr_build_patch(project = getwd(), msg = "Update STA5077Z lectures and practicals")
