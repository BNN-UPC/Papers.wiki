# Bridging the Gap Between Simulated and Real Network Data Using Transfer Learning 

**Carlos Güemes-Palau, Miquel Ferriol-Galmés, Jordi Paillisse Vilanova, Albert López-Brescó, Pere Barlet-Ros, Albert Cabellos-Aparicio**

## Abstract

Machine Learning (ML)-based network models provide fast and accurate predictions for complex network behaviors but require substantial training data. Collecting such data from real networks is often costly and limited, especially for critical scenarios like failures. As a result, researchers commonly rely on simulated data, which reduces accuracy when models are deployed in real environments.
To address this, we propose a hybrid approach leveraging transfer learning to combine simulated and real-world data. Using RouteNet-Fermi, we show that fine-tuning a pre-trained model with a small real dataset significantly improves performance. Our experiments with OMNeT++ and a custom testbed reduce the Mean Absolute Percentage Error (MAPE) in packet delay prediction by up to 82%. With just 10 real scenarios, MAPE drops by 37%, and with 50 scenarios, by up to 48%.

## Resources:
The repository with the code can be found here: [CODE](https://github.com/BNN-UPC/RouteNet_Fermi_Transfer_Learning)