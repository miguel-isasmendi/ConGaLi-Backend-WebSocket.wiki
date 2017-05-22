[**HOME**](Home) > [**PROJECT & COMMUNITY**](ConGaLi-project-and-community) > [**ABOUT**](ConGaLi-overview) > **ROADMAP**

The current release of ConGaLi is **Release -1 Roasted squalid chicken** :P.

## &nbsp;<img src="./images/adventure_map.png" alt="SDLC stages" width="22px"> SDLC stages

The roadmap will be carried on respecting the following stages that we will use during the SDLC:

1. **pre-alpha(Proof of concept)**
2. **alpha**
3. **beta**
4. **release candidate**
5. **long term support**

## &nbsp;<img src="./images/pin_cushion.png" alt="General goals" width="22px"> General goals

The planned roadmap for ConGaLi is divided as follows on the next sections.

### &nbsp;<img src="./images/map_pin.png" alt="Short term" width="20px"> Short term

<img src="./images/ARQ_impl_svc_actual.png" alt="Actual Architecture" width="300px">

_"a series of core enhancements"_

* Deploying the first version of the app on-line.
* Prepare the service to work with Docker and/or Heroku.
* Add tests and prepare the codebase to be decoupled.
* Adding specific, mostly incremental features.
* Tweaking and bug fixes to the core platform.

### &nbsp;<img src="./images/map_pin.png" alt="Mid term" width="20px"> Mid term

<img src="./images/ARQ_impl_svc_mid_term.png" alt="Middle term Architecture" height="300px">

_"Splitting the microservices"_

* Going alpha upwards.
* Creating the authentication service.
* Creating the model generic storage.
* building the scaffolding for the architecture and testing the inclusion of loopBack and NodeMQ among them.

### &nbsp;<img src="./images/map_pin.png" alt="Long term" width="20px"> Long term

![Long term Architecture][long_term_architecture]

_"adding system perturbation features and ensuring architecture sturdiness"_

* Adding random events generation and other cool stuff to the current implementation.
* Performance tweeks
* Large scale tests

[actual_architecture]: ./images/ARQ_impl_svc_actual.png
[mid_term_architecture]: ./images/ARQ_impl_svc_mid_term.png
[long_term_architecture]: ./images/ARQ_impl_svc_long_term.png