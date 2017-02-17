# Random
Welcome to the prickly-poindexter wiki!

![Their biggest mistake was bringing Rachael Ray and Emeril to tour the lab and sign off on the project.  That's when Spielberg caught wind of it.](https://imgs.xkcd.com/comics/forks_and_spoons.png)

```
Linking gh: https://github.com/funky-cactus/prickly-poindexter/issues/1
```

# /LibreTime/libretime/wiki/Issue_Snippets
Feel free to use the snippets as you see fit and also to change them so they make sense depending on the situation (ie. use Cheers vs. Regards or sprinkle with emojis).

Most of them where written using text snippets from the C4 specification with changes made to make them sound friendly rather than RFCy.

## General Snippets:
These snippets are made available to everyone who would like to help out with triaging bugs and supportings users.
### Community Welcome Opening
Use this opening when communicating with new members of the community.
```
Hello @[name]

Welcome to the LibreTime community. We are glad to have you on board. 
Help us keep LibreTime open and inclusive by following our [Code of Conduct (CoC)](https://github.com/LibreTime/code-of-conduct/blob/master/CODE_OF_CONDUCT.md). 
Feel free to let us know if [CONTRIBUTING.md](https://github.com/LibreTime/libretime/blob/master/CONTRIBUTING.md)
is lacking anything you need to get onboarded rapidly.
```

After this introductory snippet, go on and address the community members 
needs. The FAQ cases might contain an answer below. If you need to craft 
one, please consider adding it below so other maintainers can profit.

### Needs more information

When an issue needs more info:

```
Hello @[name]

Thank you for your [choose one: feature request, idea, suggestion, solution].
We are trying to ensure that the release history of LibreTime is a list of 
meaningful issues logged and solved. To achieve this we need you to help out 
by only logging explicitly documented and provable issues (see
[C4:2.4](https://rfc.zeromq.org/spec:42/C4/#24-development-process) for 
details on this process).

I'm sure you have a valid issue at your hands. Please help us narrow it down 
by providing more information so we can get the docs updated and reproduce it
on our side.

[insert pointers to what we need to know]
```

#### No Version Info

```
Please specify the full version of LibreTime you are using. We will also need 
to know what OS your install is on and how you installed it.

If you installed from source (ie. by cloning or downloading this repo or a 
legacy upstream fork) we need to know the exact commit you installed. If you 
got it from GitHub, navigate to the branch or repo you install and press 
<kbd>Y</kbd> before copying the URL, this is the URL we need to help 
diagnose your issue.

Thanks,

[your name]
```

### No error message and/or logs

```
# TBD
```

## Administrator Snippets:

These snippets are for the use of the project Administrators and help them fulfill their C4 duties.
### Contributor Invite
To reach em and maybe assign issues that we know a member contributor has knowledge on. Getting on the Team behind this has no write rights to the repos but all contributors can be reached through `@LibreTime/Contributors`. 
### Maintainer Invite 

```
Dear @[name]

Thank you for contributing to LibreTime in a meaningful way. With 
contributions such as [add some examples]
you have demonstrated that you are well able to make correct 
patches, and clearly understand the project goals.

Therefore, we would like to invite you to become one of the 
maintainers of LibreTime. The duties of a maintainer are 
outlined in [C4, 2.4](https://rfc.zeromq.org/spec:42/C4/#24-development-process). 
Below is an excerpt detailing a maintainers role.

> 12. To accept or reject a patch, a Maintainer SHALL use the Platform interface.
> 13. Maintainers SHOULD NOT merge their own patches except in exceptional cases, such as non-responsiveness from other Maintainers for an extended period (more than 1-2 days).
> 14. Maintainers SHALL NOT make value judgments on correct patches.
> 15. Maintainers SHALL merge correct patches from other Contributors rapidly.
> 16. Maintainers MAY merge incorrect patches from other Contributors with the goals of (a) ending fruitless discussions, (b) capturing toxic patches in the historical record, (c) engaging with the Contributor on improving their patch quality.

Please let me know if you would like to join the community and I will set you 
up with the right team membership.

Thanks again for your hard work!

Regards,

[your name]
```

When the contributor accepts

```
Hi @[name]

Thank you for getting back to me and welcome aboard. I sent you a GitHub invite to
the Maintainers team. As a member of that team you can now merge pull requests on
the main LibreTime repos.

To make life easier for maintainers we have prepared some snippets to use when 
engaging with the community in your capacity as a maintainer. You can find them 
in the [wiki](https://github.com/LibreTime/libretime/wiki/Issue_Snippets). Feel 
free to edit them and add more as you see fit.

You will also be notified when people try to reach the @LibreTime/Maintainers
team identifier. In fact everyone should have just been messaged so they can
welcome you aboard.

Regards,

[your name]
```

When the contributor declines

```
Hi @[name]

Thank you for getting back to me. Regardless of your decision, having you on board
as a contributor is valuable to us.

Let us know if your situation changes and you are ready to reconsider our offer.

Thanks again for being part of our community.

Regards,

[your name]
```