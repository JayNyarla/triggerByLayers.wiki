## Use case
Let us introduce yourself to the package via a simple use case. We plan to align the Phone field of an account with its related contacts with a trigger. A trigger on account with after update context. We design the functionality (we call it "Layer") as a single independent unit. We proceed in the following way:

1. The trigger on account is created with one simple line of code;
2. the layer is registered on the custom metadata **Trigger Layer Table**;
3. an Apex class with a certain structure is developed.

## Register the layer
Go to **Setup/Custom Metadata Types/Trigger Layer Table/Manage Records**. Press **New** to create a new record and configure it. The image below shows the record creation. The fields **Object** and **Context** refer to the object of the trigger and its context. The flag **is Active** allows to deactivate the layer, the Apex Class field must contain the name of the class with the layer.
![image](https://user-images.githubusercontent.com/57491831/82666818-ef966780-9c36-11ea-8308-05da097cc574.png)
