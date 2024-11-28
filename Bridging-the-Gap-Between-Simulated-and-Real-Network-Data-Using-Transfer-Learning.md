# Bridging the Gap Between Simulated and Real Network Data Using Transfer Learning 

**Carlos Güemes Palau, Miquel Ferrior Galmés, Jordi Paillisse Vilanova, Albert López Brescó, Pere Barlet Ros, Albert Cabellos Aparicio**

## Abstract

Machine Learning (ML)-based network models have demonstrated exceptional performance and efficiency, offering fast and accurate predictions for complex network behaviors. However, these models require substantial data for training, which can be challenging to obtain from real networks due to high costs and the difficulty of capturing critical scenarios like network failures. To overcome this, researchers often rely solely on simulated data. However, due to the differences between the two, relying solely on simulated data results in less accurate and reliable models when deployed in production environments. To address this issue, we propose a hybrid approach that leverages transfer learning to combine simulated and real-world data, improving model accuracy. Using the RouteNet-Fermi model, we demonstrate that fine-tuning a pre-trained model with a small real-world dataset significantly enhances prediction performance. Our experiments, conducted with data from the OMNeT++ simulator and our custom testbed network, show that this approach reduces the Mean Absolute Percentage Error (MAPE) by up to 82\% compared to models trained without fine-tuning with the few real-world data.

## Resources:
The repository with the code can be found here: [CODE](https://github.com/BNN-UPC/RouteNet_Fermi_Transfer_Learning)