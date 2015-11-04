The PSK team meets in Slack bi-weekly to discuss project progress, priorities and releases. Our notes have traditionally been in Google Docs / email but we're switching to the wiki for now.

## Wednesday, 4 Nov

### Agenda

* Next release
  * Moving away from `dom-bind` - we haven't heard back from Taylor/core team about final call on the pattern here. Let's defer to the next major release to be certain?
  * [Deployment to gh-pages task](https://github.com/PolymerElements/polymer-starter-kit/issues/459) - Chuck has spent a bunch of time exploring how to get this right. Let's move to fresh PR and decide on baking this in vs. recipe.
  * Auditing our npm dependencies and making better use of shrinkwrap. Suggest we move to next milestone? 
  * JSCS [support](https://github.com/PolymerElements/polymer-starter-kit/pull/330). Looks like some further work remaining to address Sam's review. Note: We now have https://github.com/google/eslint-config-google and we'll be trying to move more Google projects over to ESLint. Do we still want JSCS support for this release?
* Starter Kit docs by Kayce have been [reviewed by Arthur](https://github.com/Polymer/docs/pull/1351)
* Anything else?