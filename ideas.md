# Ideas

## Defining Semantic Elements

- Defining new semantic elements (e.g. *Poetry*) and evaluate whether they can be Pandoc-compatible.
- Consider updating Pandoc if it limits us.
- Write a post summarizing our findings & approach (research)

## v2 Web (Lite) Version

v2 already has Guest Editing: when you share a document the other person may join as guest. This means that they don\'t have to download the whole project (Git repo). Guest editing can be a good fit for a hosted (lite) version of the app: You edit a bunch of documents people have shared with you and they (the hosts) manage the respective Git repo where the document belongs. Something like this will be a Google-Docs-like experience, which will be familiar to most people.

There is a tension involved here: as much as possible, we want to make the underlying artifacts and workflows transparent to users. The success of cloud SAAS apps has resulted in users essentially getting de-skilled in how to use computers and get agency over their data and digital life. At least to an extent, we want to invert this trend. We believe that people can learn how to manage files and folders in their filesystem and also some fundamentals about how an artifact evolves over time (e.g. Git and basic workflows). On the other hand, design should simplify things as much as possible, and therefore it could make sense to avoid introducing Git and its workflows to be able to use v2. A web lite version could offer some basic capabilities and a non-enshittified experience to users while gradually leading them to setup a project locally if they want more agency/control/performance.

Technically, the app is already built on web technologies (Electron), so the task doesn\'t feel intimidating.
