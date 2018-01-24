![](commons.png) 

![](fao.png)

# Conditioning Operating Models

The tuna Regional Fisheries Management Organisations (tRFMOs) are increasingly using Management Strategy Evaluation to develop robust management advice. This requires the conditioning of Operating Models that simulate resource dynamics and monitoring data. In this project the various approaches adopted by the tRFMOs
are reviewed and procedures for proposing, validating, accepting and weighting OM scenarios evaluated.
 
There are four areas of work that will lead to papers for the tRFMO scientific committees and peer review papers, namely

+ Review.
+ Optimal Grid Design in Operating Models: Work Smarter, Not Harder.
+ Cross-validation I
+ Cross-validation II

# An Objective Procedure for the Validation of Operating Models Conditioned on Stock Assessment Datasets
## Goal

The goal is to develop an objective transparent method for the validation of Operating Models (OMs) conditioned on stock assessment datasets

Model validation examines if a model family should be modified or extended, and is complementary to model selection and hypothesis testing. In contrast model selection searches for the most suitable model within a family, whilst hypothesis testing examines if the model structure can be reduced. 

## Background

When conducting Management Strategy Evaluation (MSE) an important step is the development of the Operating Model (OM); since once the OMs and objectives have been agreed there is a “best” management procedure (MP) and the task of MSE is to find it. The OM has to be conditioned on data, knowledge and hypotheses that reflect uncertainty about the dynamics. This requires developing scenarios for alternative model structures and datasets, validation of the OM and rejection and weighting of the scenarios. 

Often OM and stock assessment models are compared by comparing estimates of quantities that can not be actually compared, i.e. time series of fishing mortality and biomass. In contrast in Oceanography and other disciplines models are validated using cross-validation, a technique for evaluating the predictive error of a model by testing it on a set of data not used in fitting.  There is often insufficient data, however, in stock assessment datasets to allow some of it to be kept back for testing. A more sophisticated way to create test datasets is, like the jackknife, to leave out one (or more) observation at a time. Cross validation then allows prediction residuals to be calculated, i.e. the difference between an observation and its out-of-sample predicted value. 

If the data are regarded as being representative of the dynamics of the resource then they can be used as a model-free validation measure. This allows examination of prediction errors to be used for validation, rejection of models and indicating useful directions in which the model could be improved. Cross-validation can also help to identify which data series are appropriate for use as empirical indicators in a model free MP and for specifying measurement error for generating resource monitoring data by the Observation Error Model (OEM) when projecting forward.

## Activities

In the absence of formal validation methods instead when conditioning OMs they are often compared to the stock assessment which means that the OM can not be used to evaluate the stock assessment. Cross-validation is an objective way to reject models amd to weight hypotheses. 

To devlop a cross-validation procedure and to show how it can be used to validate assessment and operating models a small WG will convene to in order to

+ Validate models and scenarios
+ Show how to extend model structure
+ Propose how to develop scenarios based on alternative data weighting schemes and model structures
+ Condition an OEM, i.e. by identifying the error structure of CPUE series

This requires two meetings to agree the model structures and scenarios to use and the diagnostics to compare them. These procedure will then be run before a second small meeting to synthesise the results.

As a case study of conditioning OMs using fisheries dependent datasets using a stock assessment paradigm the 2017 Atlantic bluefin assessment will be used. This is because a variety of assessment models were used, i.e  virtual population analysis, state-space and integrated models, a variety of new datasets are available and an OM is being developed. In 2017 the stock assessment and OM scenarios were compared mainly by reference to historical trends of SSB and F from the stock assessment. Although a number of stock assessments models and scenarios were run, it was not possible to select scenarios using AIC as datasets and both model structures varied across the scenarios.  This is important since OM scenarios were mainly compared to historical stock assessment trends   

## Workplan

The  main activities are to propose, implement and run the validation procedure, make the code available to others, document the work and it present to the scientific community.

This requires three main tasks

+ [Develop the cross-validation procedure](https://github.com/laurieKell/xval/wiki/Procedure)
+ [Implement and run the procedure](https://github.com/laurieKell/xval/wiki/Running)
+ [Synthesis results](https://github.com/laurieKell/xval/wiki/Synthesis)
