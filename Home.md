# Menu-Bot 
This bot demonstrates several concepts at once. At a high level, it offers a fully guided flow so that the user is always aware of their options on any given conversation turn. When bots leave conversations open-ended, users often don't know what to do or say - guiding conversations with buttons (even if you also support natural language) helps mitigate this issue. We construct the guided conversation by first welcoming the user, and then by using waterfall dialogs and prompts to communicate with our user. Here's a quick peek at one of this bot's conversation flows: 

![DonateDialog GIF](https://github.com/ryanvolum/menu-bot/blob/master/wiki_assets/DonateDialog.gif)

## Welcoming the User
If our bot doesn't proactively welcome a user, then the user won't have any sense for what the bot is capable of doing. Take a look at in-depth [botbuilder document](https://docs.microsoft.com/en-us/azure/bot-service/bot-builder-send-welcome-message?view=azure-bot-service-4.0&tabs=csharp%2Ccsharpmulti%2Ccsharpwelcomeback) for more details. In this case we welcome our user by listening for any incoming `ConversationUpdate` activities in our `onTurn` function, validating that a new member was added, sending a message, and starting a dialog: 

**Javascript**
```js
if (turnContext.activity.type === ActivityTypes.ConversationUpdate) {
    if (this.memberJoined(turnContext.activity)) {
        await turnContext.sendActivity(`Hey there! Welcome to the food bank bot. I'm here to help orchestrate 
                                        the delivery of excess food to local food banks!`);
        await dialogContext.beginDialog(MENU_DIALOG);

```
**C#**
```csharp
if (turnContext.Activity.Type == ActivityTypes.ConversationUpdate)
{
    if (this.MemberJoined(turnContext.Activity))
    {
        await turnContext.SendActivityAsync("Hey there! Welcome to the food bank bot. " +
            "I'm here to help orchestrate the delivery of excess food to local food banks!");
        await dialogContext.BeginDialogAsync(MENU_DIALOG, null, cancellationToken);
    }
}
```

The member joined function is just a helper to abstract away some of the complexity of determining whether a member joined the conversation (as opposed to the bot): 

**Javascript**
```js
memberJoined(activity) {
    return ((activity.membersAdded.length !== 0 && (activity.membersAdded[0].id !== activity.recipient.id)));
}
```
**C#**
```csharp
private bool MemberJoined(Activity activity)
{
    return ((activity.MembersAdded.Count != 0 && (activity.MembersAdded[0].Id != activity.Recipient.Id)));
}
```

## Waterfall Dialogs and Prompts
This sample uses the botbuilder's waterfall dialog and prompt abstractions to model its conversation. At a high level, a waterfall dialog is an array of functions to run step-by-step on each conversation turn. Waterfall dialogs are great for expressing rigid conversations, where a specific series of steps should always occur. They're not so good for expressing conversations with lots of context switching. In this case our "food bank bot" should follow a fairly regimented flow to get users to the information they need, so waterfall dialogs are a great choice!

Before setting up our dialogs, we need to make sure to have a place for them to save their state. Specifically, dialogs need to know where they are in a conversation in order to kick off the right step. Let's take a step back to show how we plumb our state management - if you've already set this up, feel free to skip ahead to the [Creating a Waterfall](https://github.com/ryanvolum/menu-bot/wiki#creating-a-waterfall-dialog) section. 

### Setting up State 
We create our `ConversationState` instance in our index.js by first creating a `MemoryStorage` instance and passing it to the `ConversationState` constructor:

**Javascript**
```js
const memoryStorage = new MemoryStorage();
const conversationState = new ConversationState(memoryStorage);
```
**C#**
```csharp
IStorage dataStore = new MemoryStorage();
var conversationState = new ConversationState(dataStore);
```
We could have passed the `MemoryStorage` constructor a storage provider (Azure Tables, Azure Cosmos, etc.), which would allow `ConversationState` to then get and set state against that external provider. For now we'll keep it empty, which will instead store everything in memory. 

Next, we ensure our bot can get access to that `ConversationState` instance, by passing it in the bot constructor in Node.js, or in .NET by initializing a State accessor class which is passed into the IBot constructor through dependency injection: 

**Javascript**
```js
const myBot = new FoodBot(conversationState);
```
**C#**
```csharp
// The dialogs will need a state store accessor. Creating it here once (on-demand) allows the dependency injection
// to hand it to our IBot class that is create per-request.
var accessors = new food_botAccessors(conversationState)
{
    ConversationDialogStateAccessor = conversationState.CreateProperty<DialogState>(food_botAccessors.DialogStateName),
};
```

### Creating a Waterfall Dialog
Now that our bot has a place to save its state, we create a `dialogState` property and a `DialogSet`. We make both of these properties of our bot class to best organize our bot: 

**Javascript**
```js
constructor(conversationState) {
     this.conversationState = conversationState;
     this.dialogState = this.conversationState.createProperty(DIALOG_STATE_PROPERTY);
     this.dialogs = new DialogSet(this.dialogState);
```
**C#**
```csharp
public Food_botBot(food_botAccessors accessors, ILoggerFactory loggerFactory)
{
    // Configure dialogs.
    this._dialogs = new DialogSet(accessors.ConversationDialogStateAccessor);
```
Now we can create our waterfall dialog and add it to the `DialogSet`. A waterfall dialog has a unique string name for persisting and reusing it. In this case we're using the `MENU_DIALOG` variable (declared at the top of our code) as our dialog's name: 

**Javascript**
```js
        this.dialogs.add(new WaterfallDialog(MENU_DIALOG, [
            this.promptForMenu,
            this.handleMenuResult,
            this.resetDialog,
        ]));
```
**C#**
```csharp
    WaterfallStep[] steps = new WaterfallStep[] 
        {
            this.PromptForMenuAsync,
            this.HandleMenuResultAsync,
            this.ResetDialogAsync
        };
    this._dialogs.Add(new WaterfallDialog(MENU_DIALOG, steps));
```
As mentioned above, a `WaterfallDialog` is just an array of functions that will run in series. This waterfall dialog is composed of three functions, each called a `step`. We could declare these functions anonymously (inline and without a name), but chose to refer to them this way to better organize our code. Let's take a look at the first function: 

**Javascript**
```js
    async promptForMenu(step) {
        return step.prompt(MENU_PROMPT, {
            choices: ["Donate Food", "Find a Food Bank", "Contact Food Bank"],
            prompt: "Do you have food to donate, do you need food, or are you contacting a food bank?",
            retryPrompt: "I'm sorry, that wasn't a valid response. Please select one of the options"
        });
    }
``` 
**C#**
```csharp
    private async Task<DialogTurnResult> PromptForMenuAsync(WaterfallStepContext stepContext, CancellationToken cancellationToken)
    {
        return await stepContext.PromptAsync(MENU_PROMPT, 
            new PromptOptions
            {
                Choices = ChoiceFactory.ToChoices(new List<string> { "Donate Food", "Find a Food Bank", "Contact Food Bank" }),
                Prompt = MessageFactory.Text("Do you have food to donate, do you need food, or are you contacting a food bank?"),
                RetryPrompt = MessageFactory.Text("I'm sorry, that wasn't a valid response. Please select one of the options")
            },
            cancellationToken);
    }
```
In this function, we prompt the user with three choices, "Donate Food", "Find a Food Bank" and "Contact Food Bank". Just as our dialog had a name, we need to name prompts as well. In this case, we're calling this choice prompt by the name `MENU_PROMPT`. We also register this choice prompt in our bot's constructor, so that we can reuse it throughout the bot:

**Javascript**
```js
    this.dialogs.add(new ChoicePrompt(MENU_PROMPT));
```
**C#**
```csharp
    this._dialogs.Add(new ChoicePrompt(MENU_PROMPT));
```
When we call our prompt, we defined three properties: `choices`, `prompt`, and `retryPrompt`. `choices` is the array of options, which will ultimately render as `suggestedActions`: buttons that only exist for one turn. `prompt` is the text we actually want to prompt the users with. `retryPrompt` is the text that the bot will use if a user replies with something other than the button text. 

In our next dialog step, we parse the user's answer: 

**Javascript**
```js
    async handleMenuResult(step) {
        switch (step.result.value) {
            case "Donate Food":
                return step.beginDialog(DONATE_FOOD_DIALOG);
            case "Find a Food Bank":
                return step.beginDialog(FIND_FOOD_DIALOG);
            case "Contact Food Bank":
                return step.beginDialog(CONTACT_DIALOG);
        }
        return step.next();
    }
```
**C#**
```csharp
    private async Task<DialogTurnResult> HandleMenuResultAsync(WaterfallStepContext stepContext, CancellationToken cancellationToken)
    {
        switch (((FoundChoice)stepContext.Result).Value)
        {
            case "Donate Food":
                return await stepContext.BeginDialogAsync(DONATE_FOOD_DIALOG, null, cancellationToken);
            case "Find a Food Bank":
                return await stepContext.BeginDialogAsync(FIND_FOOD_DIALOG, null, cancellationToken);
            case "Contact Food Bank":
                return await stepContext.BeginDialogAsync(CONTACT_DIALOG, null, cancellationToken);
            default:
                break;
        }
        return await stepContext.NextAsync(cancellationToken: cancellationToken);
    }
```
As you can see, the value of the user's response shows up in `step.result.value`. We use a switch case to determine which answer they gave and begin the next dialog as necessary. Note that we have no `default` handler logic in our switch case. This is because our dialog will only ever get to this step if user entered one of the valid inputs (or clicked a button). 

Depending on which button was clicked, we call the `beginDialog` method with the name of other dialogs that we've defined. We'll get into how we defined those other dialogs in [Creating Component Dialogs](https://github.com/ryanvolum/menu-bot/wiki#creating-component-dialogs), but for now suffice it to say that `beginDialog` pushes another dialog onto a dialog stack such that subsequent messages get sent to the new dialog until it finishes. Once that dialog finishes, we come back to the last step of our Main Menu dialog: 

**Javascript**
```js
async resetDialog(step) {
    return step.replaceDialog(MENU_DIALOG);
}
```
**C#**
```csharp
    private async Task<DialogTurnResult> ResetDialogAsync(WaterfallStepContext stepContext, CancellationToken cancellationToken)
    {
        return await stepContext.ReplaceDialogAsync(MENU_DIALOG, null, cancellationToken);
    }
```
This one-line function enables us to build a "message loop". Basically, when we've finished a conversation flow we get to this step, which takes us back to the beginning of the main menu. We accomplish this by replacing the current Main Menu dialog with itself, using the `replaceDialog` function. The bot will now start back at the first step of the Main Menu dialog, accomplishing our goal of never leaving a user in the dark about what they can do on a specific turn. 

### Orchestrating Our Dialog from the onTurn Function
Now that we've created and added our `WaterfallDialog` to our `DialogSet`, we need to let our bot know when to start and continue it. Most of this code will be fairly boilerplate for any bot that uses dialogs. As a quick refresher, the `onTurn` function is the function that gets called on every single turn. That means any time we get a message from our user, we run the `onTurn` function. `onTurn` receives a context object as a parameter, which bundles up the incoming activity and several conversational helpers for orchestrating the conversation. Let's take a look at this bot's `onTurn` function. 

We start by creating a `dialogContext`: 

**Javascript**
```js
    async onTurn(turnContext) {
        const dialogContext = await this.dialogs.createContext(turnContext);
```
**C#**
```csharp
    public async Task OnTurnAsync(ITurnContext turnContext, CancellationToken cancellationToken = default(CancellationToken))
    {
        var dialogContext = await this._dialogs.CreateContextAsync(turnContext, cancellationToken);
```
This dialog context contains helpers to assess the state of our dialogs. In this case, we'll use it to determine if there is an active dialog, and to continue it if there is. Note that we only do this when we receive messages from the user (Message Activities):  

**Javascript**
```js
        if (turnContext.activity.type === ActivityTypes.Message) {
            if (dialogContext.activeDialog) {
                await dialogContext.continueDialog();
...
```
**C#**
```csharp
    if (turnContext.Activity.Type == ActivityTypes.Message)
    {
        if (dialogContext.ActiveDialog != null)
        {
            await dialogContext.ContinueDialogAsync(cancellationToken);
...
```

If there is no active dialog, we go ahead and start our Main Menu dialog: 

**Javascript**
```js
            } else {
                await dialogContext.beginDialog(MENU_DIALOG);
            }
```
**C#**
```csharp
        }
        else
        {
            await dialogContext.BeginDialogAsync(MENU_DIALOG, null, cancellationToken);
        }
```

When we start or continue a dialog from our `onTurn`, the dialog will run the appropriate step(s) (waterfall functions), and then return. It's therefore important for us to save all state changes at the end of our `onTurn` function. Remember that we're saving our dialog's state through our `ConversationState` instance. If we don't actually call `conversationState.saveChanges`, they won't be persisted and we'll never move on to subsequent dialog steps:

**Javascript**
```js
        await this.conversationState.saveChanges(turnContext);
```
**C#**
```csharp
        await _accessors.ConversationState.SaveChangesAsync(turnContext);
```
The rest of the `onTurn` function contains the welcome code which we looked at in [Welcoming the User](https://github.com/ryanvolum/menu-bot/wiki/Home/_edit#welcoming-the-user). 

### Creating Component Dialogs
Now that we've taken a look at our top-level waterfall dialog, let's dive into the other dialogs in this bot. If you navigate through the project directory, you'll find a folder called `dialogs` with three files: `DonateFoodDialog.js`, `FindFoodDialog.js` and `ContactDialog.js`. We declare these dialogs outside of our `bot.js` for a few reasons. For one, building all of our conversation flow in one file would get unmanageable. It would be near impossible to work collaboratively with other developers in that same file. Separating dialogs also allows us to treat them as reusable modules - we could use them multiple times in the same bot, or even publish them to be used in other bots. In order to achieve this modular behavior, we rely on `ComponentDialogs`, which act as a module for a dialog or multiple dialogs. Let's take a look at the `FindFoodDialog`. 

Our dialog inherits from `ComponentDialog` and takes a dialogId: 

**Javascript**
```js
class DonateFoodDialog extends ComponentDialog {
    constructor(dialogId) {
        super(dialogId);
```
**C#**
```csharp
public class DonateFoodDialog : ComponentDialog
{
    public DonateFoodDialog(string dialogId) : base(dialogId)
    {
        ...
```
The constructor then sets `this.initialDialogId` to the name of our waterfall dialog:

**Javascript**
```js
    // ID of the child dialog that should be started anytime the component is started.
    this.initialDialogId = dialogId;
```
**C#**
```csharp
    // ID of the child dialog that should be started anytime the component is started.
    this.InitialDialogId = dialogId;
```

In this case our waterfall dialog will have the same name as our Component Dialog, since it's the only dialog in our Component Dialog. If we choose not to explicitly set `this.initialDialogId`, it will automatically be set to the first dialog added to the ComponentDialog. Next, we add a `ChoicePrompt` that we will be using in our waterfall dialog, just as we did in our Main Menu dialog: 

**Javascript**
```js
    this.addDialog(new ChoicePrompt('choicePrompt'));
```
**C#**
```csharp
    this.AddDialog(new ChoicePrompt("choicePrompt"));
```

And we then add our waterfall dialog: 

**Javascript**
```js
this.addDialog(new WaterfallDialog(dialogId, [
    async function (step) {
        return await step.prompt('choicePrompt', {
            choices: getValidPickupDays(),
            prompt: "What day would you like to pickup food?",
            retryPrompt: "That's not a valid day! Please choose a valid day."
        });
    },
    async function (step) {
        const day = step.result.value;
        let filteredFoodBanks = filterFoodBanksByPickup(day);
        let carousel = createFoodBankPickupCarousel(filteredFoodBanks)
        return step.context.sendActivity(carousel);
    }
]));
```
**C#**
```csharp
this.AddDialog(
    new WaterfallDialog(dialogId, new WaterfallStep[]
        {
            async (stepContext, ct) =>
            {
                return await stepContext.PromptAsync(
                    "choicePrompt",
                    new PromptOptions
                    {
                        Choices = ChoiceFactory.ToChoices(ScheduleHelpers.GetValidDonationDays()),
                        Prompt = MessageFactory.Text("What day would you like to donate food?"),
                        RetryPrompt= MessageFactory.Text("That's not a valid day! Please choose a valid day.")
                    },
                    ct
                );
            },
            async (stepContext, ct) =>
            {
                var day = ((FoundChoice)stepContext.Result).Value;
                var filteredFoodBanks = ScheduleHelpers.FilterFoodBanksByDonation(day);
                var carousel = ScheduleHelpers.CreateFoodBankDonationCarousel(filteredFoodBanks).AsMessageActivity();

                // Create the activity and attach a set of Hero cards.
                await stepContext.Context.SendActivityAsync(carousel);
                return await stepContext.EndDialogAsync();
            }
        }
    )
```

Note that instead of declaring the steps of the waterfall as members of the class, we just coded them inline as anonymous functions. We took this approach here since we know we'll only use these functions once, and because the code footprint is fairly small. 

As with our Main Menu dialog, this waterfall is an array of functions. The first prompts users for an array of days (determined by a helper method that process a JSON schedule). The second handles the response by creating a carousel of cards that display food banks open on the selected day. To create cards and carousels, we use the `CardFactory` in the `botbuilder` package. See `schedule-helpers` to see the full implementation, and check out the [Add Media to Messages](https://docs.microsoft.com/en-us/azure/bot-service/bot-builder-howto-add-media-attachments?view=azure-bot-service-4.0&tabs=csharp) Azure doc for more information about Hero Cards and carousels. 

### Persisting State throughout a Dialog
Sometimes a dialog needs to persist some information to be used on a later step. Take a look at the Contact conversation flow below:

![ContactDialog GIF](https://github.com/ryanvolum/menu-bot/blob/master/wiki_assets/ContactDialog.gif)

 **Note**: this flow isn't actually sending a food bank a message, so feel free to test the bot yourself!

You can see that we gather the user's email address, the message they want to send and the name of the food bank they want to send it to. We then use all that information to send a message to a food bank. But how are we persisting this information throughout the lifetime of the dialog? 

Let's take a look at the `ContactDialog` dialog. Like our other Component Dialogs, we're anonymously creating an array of functions that the bot will run through one at a time: 

**Javascript**
```js
    this.addDialog(new WaterfallDialog(dialogId, [
    ...
    ]
``` 
**C#**
```csharp
    this.AddDialog(
        new WaterfallDialog(dialogId, new WaterfallStep[]
            {
                ...
```
These functions prompt users for the name of the Food Bank they want to contact (using `ChoicePrompt`), their email address (using `TextPrompt`) and the message they want to send (also using `TextPrompt`). It also asks them to confirm that they want to send a message, which uses `ConfirmPrompt`. When we gather a piece from the user that we know we'll need later, we save it to the **WaterfallStepContext** `values` dictionary: 

**Javascript**
```js
// Persist the email address for later waterfall steps to be able to access it
step.values.email = step.result;
```
**C#**
```csharp
    const string EMAILADDRESS = "emailAddress";
    ...
    stepContext.Values.Add(EMAILADDRESS, (string)stepContext.Result);
```

Then on later turns we can access that property on the same `values` dictionary!

**Javascript**
```js
sendFoodBankMessage(step.result.foodBankName, step.result.message, step.result.email);
```
**C#**
```csharp
    ScheduleHelpers.SendFoodbankMessage(
        (string)stepContext.Values[FOODBANKNAME], 
        (string)stepContext.Values[EMAILADDRESS], 
        (string)stepContext.Values[MESSAGE]);
```
