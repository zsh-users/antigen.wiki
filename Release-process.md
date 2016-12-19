Every release comes from the necessity to address bugs, add or change features.
With that in mind every release has a testing phase of days or weeks, depending if it's a minor/patch version or a major, as per [semver](http://semver.org/spec/v2.0.0.html)

### Release schedule

Releases are scheduled bi-weekly for minor/patch versions. Major version may take a month or two, depending on the version load.

You may see the scheduled milestones [here](https://github.com/zsh-users/antigen/milestones). You can also see the planning in [our Trello board](https://trello.com/b/P0xrGgfT/antigen).

### Process step-by-step

    make release
    # vi will open up with VERSION file loaded
    # Edit the current version to be released
    
    # A new branch release/${VERSION} will be created

    # Antigen will be built and cram tests ran

    # vi will open up with README.mkd file loaded
    # Edit the README.mkd updating URLS, version references etc

    # vi will open up with CHANGELOG.md file loaded
    # Edit the CHANGELOG.md with relevant information for the release

    make publish
    # Current changes in README.mkd, CHANGELOG.md will be commited
    # into a release branch and the branch pushed upstream

Once you push `release/${VERSION}` create a new PR to `develop`. If everything is OK, merge into `develop` this way:

    git checkout develop
    git rebase -i release/${VERSION}

    # Sign release and publish
    git commit -S --amend
    git push upstream develop

Once develop is up-to-date create a new tag and a GitHub release:

    make deploy
    # ${VERSION}.tar.gz and ${VERSION}.tar.gz.sign will be created
    # .tar.gz and .sign must be added as a release artifact

    # make deploy will create a ${VERSION} tag and push it to upstream

### Release signing

We currently sign our releases with the following key: `0xD391DC9D67875F1B`. Do verify by issuing the following commands:

    gpg --recv-keys 0xD391DC9D67875F1B # Only once
    zcat {VERSION}.tar.gz | gpg --verify {VERSION}.tar.gz.sign -

If everything is OK it should print:

    gpg: Signature made Sat 10 Dec 2016 06:02:48 AM UTC using RSA key ID 67875F1B
    gpg: Good signature from "Darío Cavuotti <des@riseup.net>"

### Release checklist
- [ ] Address all PR and Issues
- [ ] Draft Release Announcement
- [ ] Make release, publish and deploy
- [ ] Update gitter channel message
- [ ] Update website