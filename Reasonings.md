Ideas, Reasoning and other text

As of now, my idea of the architecture looks like below.

![arch](architecture.svg)

##### Authorization
We cannot use AzureAD, unless there is a to me unknown way for users to register themselves, and I'm not sure I want that anyway.

We could use some local DB together with passportjs, we aren't going to save anything secret (except for passwords, which are per definition secret), but I would like to not do that if there is other options.

We could use Cognito, there is possibility for self registration, I've done it before and there is a passport strategy. I wonder how Google Firebase is, if that is easy to use

##### Vue and Single file components
I realised Single File Components doesn't seem usable with A-Frame and webpack seems hard to handle when doing development on the phone, so I'm forgoing those nice perks for the frontend.