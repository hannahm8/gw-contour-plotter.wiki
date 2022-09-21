# Collecting things for review. 

We are using data from the Gravitational-Wave Transient Catalog 3 (GWTC-3) data release. The data product we use is `contour_data.tar.gz` from the [parameter estimation release](doi.org/10.5281/zenodo.5546662) on Zenodo. 

**Aim of this app:** to make it easy for people to create their own custom versions of Figures 8 and 9 in the [GWTC-3 paper](https://arxiv.org/abs/2111.03606). Users can choose which events to plot and which to highlight in colour. 

The plotting functions borrow heavily from the GWTC-3 catalog paper plotting scripts, which can be found [here](https://git.ligo.org/publications/O3/o3b-cbc-catalog/-/tree/master/scripts/plotting). 

## How to use the app at the moment

These are temporary instructions. The current data release does not contain the m1/m2 contours. Once we update the data release the m1/m2 contours will be added to `contour_data.tar.gz` and the app will take the contours directly from the zenodo release. 

Running the app locally and downloading the data: 

1. Clone the [app repository](https://github.com/hannahm8/gw-contour-plotter)
2. Check out the [dev-m1m2 branch](https://github.com/hannahm8/gw-contour-plotter/tree/dev-m1m2)
3. Download the contour data from the cluster: `ldas-grid.ligo.caltech.edu:/home/isobel.romero-shaw/o3b-cbc-catalog/scripts/plotting/contour_data/`
4. Move the `contour_data` directory into the `gw_contour_plotter` directory
5. See [here](https://github.com/hannahm8/gw-contour-plotter/blob/main/requirements.txt) for requirements and run using `streamlit run app.py`
