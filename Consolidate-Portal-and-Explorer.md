* _I have used different colors to mark the same concernes in different context_
* _Feel free to update the page with your thoughts since we have git history to refer back to_

## If we only keep portal, we need to solve the following:
1. ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) can we maintain a separate simple app just for the sake of telemetry[1]?
2. can we accomadate users who only have connection strings available? can we figure out what those users normally need to acomplish and keep the bare minimum in electron?
3. how soon can we remove json schema libaray's dependency, so we can add PnP functions into portal?
4. ![#c5f015](https://via.placeholder.com/15/c5f015/000000?text=+) can we replace local folder lookup with something else like promoting DMR[2]?
5. will we make the users who prefer a desktop experience unhappy?
6. how much do we care about opensouring?

## If we only keep explorer as a hosted site, we need to solve the following: 
1. ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) can we maintain a separate simple app just for the sake of telemetry[1]?
2. ![#1589F0](https://via.placeholder.com/15/1589F0/000000?text=+) should we only port dataplane functions to it?
3. will we make the users who prefer a desktop experience unhappy?
4. ![#c5f015](https://via.placeholder.com/15/c5f015/000000?text=+) can we replace local folder lookup with something else like promoting DMR[2]?
5. it needs to work with AAD, but we have lots of experience for websites
6. how to we make the cut as we are still actively contributing to portal, while explorer is not designed extensible enough that we can add large features as is right now (locale, theme, arm resource landing/picking, basically the framework that portal provides)

## If we keep both explorer as hosted site and desktop app, we need to solve the following: 
1. ![#1589F0](https://via.placeholder.com/15/1589F0/000000?text=+) should we only port dataplane functions to it?
2. can we maintain one code base that easily maintainable with all the if-elses/adaptors we need, in order to separate the following scenarios: local folder lookup, telemetry, AAD auth flow [3]
3. how to we make the cut as we are still actively contributing to portal, while explorer is not designed extensible enough that we can add large features as is right now (locale, theme, arm resource landing/picking, navigation, menu, national clouds, basically what the portal provides)


## If we keep both explorer as electron and portal, bascially as what it is right now
1. we still need to make explorer work with AAD in electron
2. we need to achieve as much parity as possible
3. harder to change the decision in the future as we got more attractions. we have more than a 1000 explorer downloads each months.
4. overall we need more resources to maintain the two code bases

## Finally there is the risks of explorer as is today:
1. DTDL keeps involving, the json library and local file parsing is lagging behind
2. its own set of bugs and requests from the community asks

[1]utilizing eventhub's node sdk to monitor SDK, and it cannot be in the controller due to listeners restrictions
[2]node.js in electron gives us the ability to open local file explorer for pnp, but in brower we can only allow users to upload some files if it is an acceptable alternative
[3]to make AAD work both for electron and hosted, the msal broswer library only works for broswer but not electron native app