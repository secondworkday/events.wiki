The SWD Events app is live on several different sites.  Each has a specific purpose.

## Dev
The "dev" site is available at [dev.socialventuresoftware.org](http://dev.socialventuresoftware.org) and is intended for development purposes.  Due to the fact that it's where active development of new features, bug fixes, and enhancements are occurring, it's likely to break often.  It should never be used for a demo or for testing.

## Test (coming soon)
The "test" site is available at [test.socialventuresoftware.org](http://test.socialventuresoftware.org) and is intended for testing purposes.  It will typically contain the latest, somewhat stable version.  The code may still have bugs and issues, but that's exactly what the test site is for: to discover bugs.

## Staging (coming soon)
The "staging" site is available at [staging.socialventuresoftware.org](http://staging.socialventuresoftware.org) and is intended for performing final testing, performance testing, and testing against a production database and server environment.  The staging site is the last step before a build gets shipped to production, so it's imperative that the experience be as close to that of production as possible.  Still, staging should not be used for demos.

## Demo
The "demo" site is available at [demo.socialventuresoftware.org](http://demo.socialventuresoftware.org) and is intended for customer and user demos.  It contains the most recent production build, or the most recent build that has been tested and requested to be shipped to demo by the demo team.  The demo site contains special demo-oriented features, such as the ability to create a fully loaded demo user with a single click, or to create a demo tenant that's pre-filled with historical user activities and data.  These features are only available on demo and not production.  The data behind demo may be wiped periodically to "clean out" the many demo tenants and accounts that accumulate over time.

## Production (coming soon)
The "production" site is available at [socialventuresoftware.org](http://socialventuresoftware.org) and is intended for real customers and users to actually use.  It is running on the fastest and most powerful cloud infrastructure, compared to the other sites, and is backed by a production database that is kept separate and secure from all other development and testing databases.