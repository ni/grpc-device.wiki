# NI GitHub Getting Started

[DevCentral GitHub wiki](https://ni.visualstudio.com/DefaultCollection/DevCentral/_wiki/wikis/AppCentral.wiki/6072/GitHub).
 
You'll need a GitHub account. At some point you'll need to join the NI organization.

# Forking

Create your own fork of the grpc-device repo. ([Contributing to projects](https://docs.github.com/en/get-started/quickstart/contributing-to-projects)).
 
Create and modify branches in your fork of the repo. Note that you can also create PRs and trigger workflow actions in your fork repository as needed.
 
When working with forks, you will need different git commands to interact with the upstream repo (or you can use the github UI). Example from [Update main branch in your fork](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/configuring-a-remote-for-a-fork):

```
git checkout main
git fetch upstream main
git merge upstream/main
git push
```
 
The following are **NOT RECOMMENDED**:
- Creating personal dev branches directly on ni/grpc-device.
- Creating long-lived dev branches anywhere (if needed, work with maintainers on an appropriate location).
- Creating shared dev branches anywhere (if needed, work with maintainers on an appropriate location).
 
When ready for submission: create a PR from your fork branch to ni/grpc-device.

# Peer Review

Some PRs are simple enough that no peer review is needed, but most reviews should be peer reviewed by one reviewer before publishing the review.
To create a peer review:
1. Push your branch to GitHub
1. Under the Pull Request section, click the Compare & pull button at the top right
1. Add the [Peer Review] tag to the beginning of the title

    ![PeerReview](https://user-images.githubusercontent.com/77176215/181109704-88768fb2-6ecd-4455-ad64-5634d4ec7e09.PNG)

1. In the description, fill out the three sections with enough detail to give reviewers context for any decisions you've made

    ![PeerReviewDescription](https://user-images.githubusercontent.com/77176215/181109948-c6e819ae-746a-4f35-a6da-b10f6c434ac8.PNG)

 
1. In the Create pull request at the bottom, click the drop-down arrow on the right and select Create draft pull request.
1. Click Draft pull request and add a single peer reviewer to review your code.
1. When the peer reviewer has signed off and you are ready to go to owners, change the title:

    ![image](https://user-images.githubusercontent.com/77176215/181110178-29fde0f1-58cd-4b4f-b368-0e7a64d0a303.png)
 
1. Scroll to the bottom and click Ready for review. This will then add owners.

    ![PublishDraftReview](https://user-images.githubusercontent.com/77176215/181110298-e6301cf5-3663-4cb8-b905-c7005eb4e30e.PNG)

# RFC - Request for Comments

An RFC PR is used to post some code up to get feedback on a specific design decision or potential implementation.
An RFC PR should not be reviewed for style and code readability and should have a very specific question asked in the form of a code comment.
 
To create an RFC review:
1. Push your branch to GitHub
1. Under the Pull Request section, click the Compare & pull button at the top right

    ![CompareAndPullButton](https://user-images.githubusercontent.com/77176215/181111044-6a1ba9a2-ba14-44c6-a515-6193079c258e.PNG)

1. Add the [RFC] tag to the beginning of the title

    ![RFCTagInTitle](https://user-images.githubusercontent.com/77176215/181111141-cbb3b3c0-d4f9-4c09-ad46-72b22f75fbed.PNG)
 
1. In the description, pose a specific question in the justification section

    ![RFCDescription](https://user-images.githubusercontent.com/77176215/181111218-1db1cf64-f241-4d02-b18d-48e3b2bbfcf1.PNG)

1. In the Create pull request at the bottom, click the drop-down arrow on the right and select Create draft pull request.

    ![DraftPullRequestDropdown](https://user-images.githubusercontent.com/77176215/181111317-fc58f3c6-125d-4dca-b59f-2c17283b7c99.PNG)

1. Click Draft pull request and add the specific technical experts you would like to ask the question to.
1. IM them to let them know they should pay attention to this review.
1. When you have the feedback you would like, do one of the following:
    1. If the PR has lots of comment threads that would add confusion to a normal PR, abandon it.
        
        ![ClosePR](https://user-images.githubusercontent.com/77176215/181111513-433c539f-2535-4c0c-b45f-f02b95fd95ac.PNG)

    1. If the PR only needs some cleanup in order to be ready for review, push those changes, change the title, and publish it.

        


