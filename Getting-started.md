## Use case
Let us introduce yourself to the package via a simple use case. We plan to align the Phone field of an account with its related contacts with a trigger. A trigger on account with after update context. We design the functionality (we call it "Layer") as a single independent unit. We proceed in the following way:

1. The trigger on account is created with one simple line of code;
2. the layer is registered on the custom metadata **Trigger Layer Table**;
3. an Apex class with a certain structure is developed.

## Create the trigger
Create a trigger on account. It will be the only trigger on this object. Name it **AccountTrigger**. One simple line of code is enough as shown in the image.

```apex
trigger AccountTrigger on Account (after update) {

    TriggerHandler.run(Account.SObjectType);
}
```
**TriggerHandler** is the class that takes care of layers execution.

## Register the layer
Go to **Setup/Custom Metadata Types/Trigger Layer Table/Manage Records**. Press **New** to create a new record and configure it. 

The image below shows the record creation. The fields **Object** and **Context** refer to the object of the trigger and its context. The flag **is Active** allows to deactivate the layer, the **Apex Class** field must contain the name of the class with the layer.

![image](https://user-images.githubusercontent.com/57491831/82668916-bf50c800-9c3a-11ea-9392-8c47ad549c44.png)
