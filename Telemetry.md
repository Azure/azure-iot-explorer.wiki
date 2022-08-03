# We are brainstorming what would be the useful information to collect. Feel free to leave any suggestions below!

https://msit.powerbi.com/links/qQl2HXcYh7?ctid=72f988bf-86f1-41af-91ab-2d7cd011db47&pbi_source=linkShare&bookmarkGuid=dc3d13cc-2ade-42d7-98d9-a636bcd05606

1. Page views and page view time. For example, the events/telemetry page may not be the most visited page, but users can have it open and running for a long period of time.
1. Internal (to Microsoft) vs external usage of the app
1. The very error that caused the app to crash (the error stack preserved in ErrorBoundary)
1. Service calls and their status code returned. If necessary, we can also add request body and response. We shall prioritize the work based on the issues being filed. For example, the very first API call we make is to 'get device list' and this is where most users had trouble with as it's the starting point.
1. We are interested to the know how many users proactively click the 'update to newer version of the app' banner.
1. Issues being reported where telemetry could help should be prioritized.
