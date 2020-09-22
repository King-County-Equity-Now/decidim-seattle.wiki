## Decidim Documentation and Administration Manual

Documentation and administration manual for Decidim can be found from the
following URLs:

- https://decidim.org/docs/
- https://docs.decidim.org/

### Customizing Content

#### Configurable Content
Explore the Admin panel (`/admin`).  Many parts of Decidim allow you to directly override the content, such as the "Help" content displayed above processes.  If available, use the Admin panel option for overriding content.

#### Decidim Core/Module Content
If you don't see a UI to update the content elsewhere in the Admin panel, you can override arbitrary content with the "Term Customizer" section (`/admin/term_customizer`). For more information on Term Customizer, check out their [docs](https://github.com/mainio/decidim-module-term_customizer/blob/master/README.md).  "Add multiple" allows you to identify "term keys" (yaml paths) based on the text content.

Once the content is updated in "Term Customizer", you'll need to restart the server for changes to go into effect (`heroku restart`).

## Why Decidim?

We considered both [Consul](https://github.com/consul/consul) and Decidim,
but were strongly recommended by the [The Participatory Budgeting Project](https://www.participatorybudgeting.org/mission/),
a nonprofit that encourages PB processes globally, to use Decidim, as it
better aligns with the steering committee PB model that is used in the US.

## Fork of a fork of a fork?

The City of Helsinki spent a bunch of time and money making some lovely
UI changes to Decidim, and we wanted to piggyback on their good work for
our Seattle Participatory Budgeting site. Additionally, the Helsinki fork has the
most users of any Decidim fork and was well-regarded by the Decidim developers
in its implementation. One particularly useful feature is the ability to merge
multiple similar proposals into a single plan that citizens can vote on.

With all customizations and modifications, try to keep the application as
maintainable as possible against the Decidim core. Try to avoid hard core
customizations which require lots of efforts to maintain over Decidim's core
updates.

## Equity data

One of the main changes we made from the City of Helsinki site (other than the
look and feel) is pulling in quantitative equity data from the City of 
Seattle's [Racial and Social Equity Index](http://data-seattlecitygis.opendata.arcgis.com/datasets/SeattleCityGIS::racial-and-social-equity-composite-index).

The Racial and Social Equity composite index combines information on race,
ethnicity, and related demographics with data on socioeconomic and health
disadvantages to identify where priority populations make up relatively large
proportions of neighborhood residents. 

Our hope is that incorporating and displaying this data empowers the steering
committee and the public to make choices that more directly benefit the
disadvantaged.
