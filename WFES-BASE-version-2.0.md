# Developer Documentation - Events and Data Structures

## Events
| Page | Event | since | Description |
|------|-------|-------|-------------|
| ~home~ | ~WFESHomePageLoaded~ | ~0.1~ | ~Wayfarer Home page (showcase) is loaded~ |
| ~home~ | ~WFESShowCaseClick~ | ~1.1~ | ~click arrow to switch between Wayspots on showcase~ |
| review | WFESReviewPageLoaded | 0.2 | review candidate page loaded  (all)|
| review | WFESReviewPageNewLoaded| 0.5 | review loaded - new candidate |
| review | WFESReviewPageEditLoaded| 0.5 | review loaded - title/location/description edit|
| review | WFESReviewPagePhotoLoaded| 0.5 | review loaded - photo edit|
| review | WFESReviewDecisionSent | 0.2 | decision made and sent to Wayfarer server |
| review | WFESReviewAppealSent| 0.9 | appeal made and sent to Wayfarer server |
| skip | WFESReviewDecisionSent | 0.2 | candidate skipped |
| profile | WFESProfileLoaded | 0.3 | user profile loaded |
| nominations | WFESNominationListLoaded | 0.4 | nominations list loaded |
| nominations | WFESNominationDetailLoaded | 0.4 | selected nomination loaded |
| nominations | WFESNominationDetailLoadedXXX | 2.2 | XXX = nomination type (NOMINATION, PHOTO, EDIT_TITLE, ...) |
| --- | WFESPropertiesLoaded | 0.6 | properties loaded |
| --- | WFESVersionChanged | 1.0 | got wf Version from request |
| all | WFESPageLoaded | 1.8 | page loaded |
| settings | WFESSettingsLoaded | 1.8 | settings page loaded |
| help | WFESHelpPageLoaded | 1.8 | help page loaded |
| map | WFESMapLoaded | 2.7 | map page loaded |
| map | WFESMapFullLoaded| 2.7 | map page loaded - all details |
| map | WFESMapLowzoomLoaded | 2.7 | map page loaded - low zoom |
| map | WFESMapLivePoisInRadius | 2.8 | click in map - pois in radius loaded |
| map/poi | WFESMapPoiImagesLoaded | 2.8 | wayspot selected - images loaded |
| map/poi | WFESMapPoiDetailsLoaded | 2.8 | wayspot selected - datails loaded |
| submit | WFESSubmitAvailable | 2.9 | submit page opened - available data loaded |
| submit | WFESGetDrafts| 2.9 | drafts loaded |
| startpage | WFESStartpageLoaded | 2.9 | startpage loaded (not logged in) |

### usage example
    ...
    function homePageLoaded() {
      // YOUR CODE HERE
    }
    window.addEventListener("WFESHomePageLoaded",homePageLoaded);
    ...

## getter
[[WFES Base version 2 getter functions]]

## setter

## public functions
[[WFES Base version 2 public functions]]

## notice
Home page (showcase) is replaced by Wayfarer map. Functionality is still implemented in WFES, but is never called by the Wayfarer web site.