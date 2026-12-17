# How to Track Google Business Profile Clicks in GA4 with UTM Tags

Clicks from your Google Business Profile usually land in GA4 as ordinary organic search. You can't tell them apart from someone who found a blog post. A tagged link fixes that in five minutes.

## The link

Use this in the **website** field of your profile. Replace the domain with yours.

```
https://www.example.com/?utm_source=google&utm_medium=organic&utm_campaign=gbp
```

Why these values:

- `utm_source=google` keeps it with your other Google traffic
- `utm_medium=organic` keeps it in the Organic Search channel in GA4
- `utm_campaign=gbp` is the part you will filter by

Use lower case everywhere. GA4 treats `GBP` and `gbp` as two different campaigns.

## Other links on the profile

| Where | Campaign value |
|---|---|
| Website button | `gbp` |
| Appointment link | `gbp-booking` |
| Posts | `gbp-post` |

## More than one location

Add the place to the campaign so each profile has its own line, for example `gbp-leeds` and `gbp-york`. Link each profile to its own location page, not to the home page.

## Where to see it in GA4

1. Open **Reports**, then **Acquisition**, then **Traffic acquisition**
2. Change the first column to **Session campaign**
3. Look for `gbp`

To see enquiries and not only visits, mark your form submission or phone click as a key event.

## Two things to check

- The page you link to has a canonical tag pointing to the clean address without the tags, so the tagged version is not treated as a separate page.
- The tagged link opens directly. If it redirects, make sure the tags are still in the address bar at the end.

## What it will not show

Calls made from the profile never reach your website, so GA4 can't count them. Use the performance section of the profile for calls and direction requests, and read the two together.

Once you can see which clicks turn into enquiries, it is much easier to decide what to improve next. That is how I plan the monthly work in my [local SEO services](https://malaikaaman.com/local-seo-services/).

Made by Malaika Aman, local SEO specialist. [Back to the checklist](./)
