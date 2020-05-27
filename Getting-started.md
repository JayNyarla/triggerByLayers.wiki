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
**TriggerHandler** is the class that takes care of the layers execution.

## Register the layer
Go to **Setup/Custom Metadata Types/Trigger Layer Table/Manage Records**. Press **New** to create a new record and configure it. 

The image below shows the record creation. The fields **Object** and **Context** refer to the API name of the object of the trigger and its context. The flag **is Active** allows to deactivate the layer, the **Apex Class** field must contain the name of the class with the layer. The **Execution Order** field is an integer indicating the position of the layer in the Apex transaction.

Press **Save** when the fields are configured.

![image](https://user-images.githubusercontent.com/57491831/82669546-ef4c9b00-9c3b-11ea-9502-5fecfbd0ce9b.png)

## Create the class for the layer
Create a class with the name specified in the **Apex Class** field of the Custom metadata. The class must extend the **TriggerLayer** abstract class overriding two methods:

* **setup** for the data preparation. This method selects the records on which working and performs the queries.
* **execute** for the logic. This method performs the work on the records, the DML operations and the callouts. 
``` apex
public without sharing class synchContact extends TriggerLayer
{
    /*
    *   Contacts that must be updated.
    */
    private List<Contact> conUpdate = new List<Contact> ();
    /*
    *   Proper casting of map with new records (SObject map).
    */
    private Map<Id, Account> newMapAcc = new Map<Id, Account> ();

    public override void setup() {
        newMapAcc = (Map<Id, Account>) newMap;
        Map<Id, Account> oldMapAcc = (Map<Id, Account>) oldMap;
        Set<Id> accIds = new Set<Id> ();
        for (Account acc : newMapAcc.values()) {
            if (acc.Phone != oldMapAcc.get(acc.Id).Phone) {
                accIds.add(acc.Id);
            }
        }
        if (!accIds.isEmpty()) {
            conUpdate = [SELECT Id, AccountId, Phone
                         FROM Contact
                         WHERE AccountId IN :accIds];
        }
    }

    public override void execute() {
        if (conUpdate != null) {
            for (Contact con : conUpdate) {
                con.Phone = newMapAcc.get(con.AccountId).Phone;
            }
            update conUpdate;
        }
    }
}
```

Some notes:
 
* Dividing the code in two methods is important: it helps the developer think in the right way. All logics on Apex fall in this structure.
* The records to work on are stored in proper containers as private attributes.
* The records of the trigger are available accessing the properties **newMap**, **oldMap**, **newList**, **oldList** of the abstract class **TriggerLayer**. A drawback is the need of casting these container for an easy use. This is due to the absence of generics in Apex.

## Conclusion
At this point the trigger and the layer are properly configured and running. Any time a functionality has to be added in trigger, a proper layer will be created and registered. In this way the custom metadata grows leaving the code clean and efficient, allowing to easily deactivate no longer needed layers and change the execution order.