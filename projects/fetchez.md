# Fetchez

:::::{div}
:class: landing-page-layout

::::{div}
:class: welcome-section-layout
# **Fetchez**

::::

::::{grid} 1 2 3 5

:::{card}
:link: https://fetchez.readthedocs.io

![rtd](/assets/images/logo-dark.svg)
Documentation
:::

:::{card}
:link: https://pypi.org/project/fetchez

![pypi](/assets/images/pypi-logo.png)
Releases on PyPi
:::

:::{card}
:link: https://anaconda.org/conda-forge/fetchez

![conda-forge](/assets/images/conda-forge-logo.png)
Releases on Conda-Forge
:::

:::{card}
:link: https://github.com/continuous-dems/fetchez

![github](/assets/images/github-logo.svg)
Source in Github
:::

:::{card}
:link: https://cudem.zulipchat.com/#narrow/channel/560691-Fetchez

![zulip](/assets/images/zulip-logo.png)
Zulip Chat
:::

::::

---

**Fetchez** is an open-source, extensible Python framework for discovering, retrieving, caching and processing geospatial data.

Fetchez provides a common foundation to compose, configure, access, process and connect geospatial data into reusable declarative workflows using standard building blocks from the **command line**, **Python**, or **YAML**.

---

## Fetch and process data:

```python
import fetchez

# Fetch Electronic Nautical Chart data from NOAA
files = fetchez.get("charts", region=[-120, -118, 33, 34], hooks=['unzip', 'filename_filter:match=.000', 'audit'])
```


## Compose reusable YAML data Bundles:

```yaml
name: terrain-subset
modules:
  - module: remote_subset
    args:
      url: https://elevation-tiles-prod.s3.amazonaws.com/geotiff/12/3627/1615.tif
      source_name: terrain
      backend: raster
      band: 1
      datatype: raster
```

Save the bundle as `~/.fetchez/modules/bundles/terrain_subset.yaml`, then access it like any other data source:

```python
import fetchez

files = fetchez.get("terrain-subset", region="Mt. Fuji")
```

:::::
