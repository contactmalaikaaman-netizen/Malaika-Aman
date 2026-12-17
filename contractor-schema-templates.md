# LocalBusiness Schema Templates for Contractors

Copy the block for your trade, replace the example details with your own, and paste it into the `<head>` of your home page. Every value below is a placeholder.

## Before you paste

- Use the most specific type that is true for you. `Plumber` is better than `LocalBusiness`.
- Only include details a visitor can also see on the page.
- If customers do not come to your address, leave out the street line and use `areaServed`.
- Do not add review stars for your own business. Google does not show them when a business marks up reviews of itself on its own site.

## Plumber

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Plumber",
  "name": "Example Plumbing",
  "url": "https://www.example.com/",
  "telephone": "+1-555-0100",
  "image": "https://www.example.com/van.jpg",
  "address": {
    "@type": "PostalAddress",
    "addressLocality": "Example City",
    "addressRegion": "EX",
    "addressCountry": "US"
  },
  "areaServed": ["Example City", "Example Town"],
  "openingHoursSpecification": {
    "@type": "OpeningHoursSpecification",
    "dayOfWeek": ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday"],
    "opens": "08:00",
    "closes": "17:00"
  }
}
</script>
```

## Other trades

Keep the same block and change only the `@type` line.

| Trade | Type to use |
|---|---|
| Roofing | `RoofingContractor` |
| Heating and cooling | `HVACBusiness` |
| Electrical | `Electrician` |
| House painting | `HousePainter` |
| Locksmith | `Locksmith` |
| General building | `GeneralContractor` |
| No exact match | `HomeAndConstructionBusiness` |

## Check it

1. Run the page through the [Schema Markup Validator](https://validator.schema.org/).
2. Run it through Google's [Rich Results Test](https://search.google.com/test/rich-results).
3. Compare the name, phone and hours with your Google Business Profile. They should match.

## What schema will not do

It helps search engines read your details. It does not push a page up by itself. Service pages, reviews and a correct Google profile do more, and the order I work in is on my page about [local SEO for contractors](https://malaikaaman.com/local-seo-for-contractors/).

Made by Malaika Aman, local SEO specialist. [Back to the checklist](./)
