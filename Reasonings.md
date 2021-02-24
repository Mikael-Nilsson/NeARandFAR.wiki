Ideas, Reasoning and other Development Notes

As of now, my idea of the architecture looks like below.

![arch](architecture.svg)

##### Authorization
We cannot use AzureAD, unless there is a to me unknown way for users to register themselves, and I'm not sure I want that anyway.

We could use some local DB together with passportjs, we aren't going to save anything secret (except for passwords, which are per definition secret), but I would like to not do that if there is other options.

We could use Cognito, there is possibility for self registration, I've done it before and there is a passport strategy. I wonder how Google Firebase is, if that is easy to use

##### Vue and Single file components
I realised Single File Components doesn't seem usable with A-Frame and webpack seems hard to handle when doing development on the phone, so I'm forgoing those nice perks for the frontend.

Update 2021: Time to ditch the possibilities of development on the phone and see if I can make A-Frame accept Single File Components

##### Database choice
I was pondering whether to use SQL or mongo, but as I hope to be able to extend the data for some of the assets, I feel like it will be more reasonable to use mongo, as the classes in that case would look like asset -<> NPC, where an NPC then would have some more properties. Or something.

I want the mongo lambdas as a layer

I'm going to have to implement some kind of auth for the admin UI, as I don't want anyone to write to the db.


##### UI
I am going to need some kind of conversation tree abilities for my NPCs to communicate with PCs. For that I'm going to need support in the frontend for drawing some kind of conversation tree. The absolute easiest is multichoice like three or four available sentences for each part of a conversation, like

"Hi there human"
- "Uhm, hi?"
- "Who's talking!?"
- "What's all this then?"
    - "I'm Crat, appointed diplomat for the rats of Hornstull, sent to invite you to speak to us, through me"
        - "Why?"
            - "We need to communicate partly with the humans, as there has been a host of problems based on the lack thereof, and partly with other rat colonies, for diplomacy, news spreading and the such. If none of these happens, both humanity and the rat species are going to die"
        - "Cool! How?"
            - "Just like you are doing now, just more of it"

I'm not sure how the conversation trees will be created, Hopefully I may be able to generate them somehow in the future, but for now the first interesting part will be how to show them on screen in a nice, not too clutttered way. Can't have NPCs yapping away to much, I imagine.


When clicking on something in map or CamView the dashboard needs to be shown. 

What do I actually show in camview, a ball? The starting conversation? 

##### Conversations
For each NPC I'll need to know
* Which conversation node PC has reached
* Which relationship level between PC and NPC
	* I see how the relationship affects what the NPC says

For each conversation node I'll need to know
* the line
* the relationship between PC and NPC
	* I see how available replies are dependent on the relationship
* How each reply affects the relationship

At the moment I think the easiest way is to place relationship status with all NPCs in localstorage, read it when loading page and 

##### Object types
As of now I'm seeing 3 types of objects in world:

* NPCs - rats, doves, squirrels. Mostly small animals, maybe deer moving about around Stockholm
* grafitti - images, and especially text shown on flat surfaces, displaying messages of different kinds. Could be an app in itself :). That might need handling and code for creation of nfts, but that shouldn't be impossible
* assets - 3D-models of rats talking to you is the dream, but as a first step I see only the speech bubbles pointing to some hole or something.