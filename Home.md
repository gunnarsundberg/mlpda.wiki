Welcome to the MLPDA wiki! MLPDA is an open-source application for the assistance of pneumonia diagnostics using machine learning. Check out our [quickstart](https://github.com/gunnarsundberg/mlpda/wiki/Quickstart) page to get up and running in minutes, or read on for recommendations, then check out [detailed usage](https://github.com/gunnarsundberg/mlpda/wiki/Detailed-Usage) to get ready for production. For technical details, see documentation for both the [frontend](https://github.com/gunnarsundberg/mlpda/wiki/Frontend) and [backend](https://github.com/gunnarsundberg/mlpda/wiki/Backend) of the application. Note: MLPDA is specifically built for medical organizations, and any results obtained should not be considered medical advice.

## Usage Recommendations

We do not currently offer a cloud hosted version of MLPDA. In order to run it, you must download the application and set it up on your own infrastructure. Here are a few things to keep in mind when getting started with MLPDA:

* MLPDA is intended for medical professionals, and in order to maintain compliance with medical laws, we recommend that there be no sign-up page. Users should be created through administrative tools only.
* We recommend making MLPDA accessible only through your workplace network.
* MLPDA does not store any patient information.
* MLPDA is open-source and can be extended to add additional functionality. Please be aware of the risks when doing this. We will not be able to respond to issues from forked or altered versions of MLPDA.
* MLPDA uses Docker to ensure portability. MLPDA is platform agnostic and works on any OS supported by Docker. For more information on Docker, see their [documentation](https://docs.docker.com/get-docker/).
* If you encounter any problems when running the software, open an issue on our [Issues](https://github.com/gunnarsundberg/mlpda/issues) page.

