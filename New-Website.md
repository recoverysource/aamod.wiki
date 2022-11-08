## Initial Setup

Follow these steps to build your own regional AA website.

 0. [Register](https://domains.google/) a domain with one of the common registrars

    - A good rule of thumb is to avoid any service that offers to build your website (BlueHost, in particular)

 1. Create an account and log in to Github
 2. Create a new free organization

    - GH Pages is restricted to one site per user/org)
    - You can alternatively register with a shared account (i.e. areaXweb) and skip this step

 3. Set up DNS:
   ```
   - A     @     185.199.108.153
                 185.199.109.153
                 185.199.110.153
                 185.199.111.153
   - AAAA  @     2606:50c0:8000::153
                 2606:50c0:8001::153
                 2606:50c0:8002::153
                 2606:50c0:8003::153
   - CNAME www   <username|project>.github.io.
   ```
 4. Copy [this repository](https://github.com/siouxfallsaa/website-template) and 
   give it a meaningful name (such as your domain)

    - Choose ``Fork`` if you would like us to periodically re-sync your site with aamod changes for you.
    - Choose ``Use this template`` to create a copy without the link.

 5. Go to the "Actions" tab in your repository and enable workflows (the workflow auto-builds your site)
 6. Copy any example content (without ``example-``) and update as appropriate:

    - ``example-config.yaml`` ([live example](https://github.com/siouxfallsaa/siouxfallsaa.org/blob/master/config.yaml))
    - ``content/example-contact.md``

 7. Update ``static/CNAME`` with your domain
 8. Update local meeting information in ``data/meetings.yaml``

    - This can be [broken down](https://github.com/siouxfallsaa/siouxfallsaa.org/tree/master/data/meetings) to file-per-meeting

 9. Wait for a successful build and deploy of your website
10. Open the `Settings` page of your repository then go to `Pages` and set `Source` to `Branch[gh-pages]`
11. Wait for DNS to propagate and verify DNS check in `Settings>Pages` passes before checking `Enforce HTTPS`
12. Introduce the website to your local groups!

## Google Maps

In order to display an interactive map along with meeting lists, a Google Maps API Key is required.
Google provides documentation to [get this API Key](https://developers.google.com/maps/documentation/embed/get-api-key).

The two settings that matter are:

- Application restrictions: `*<domain>/*`
- API restrictions: `Maps Embed API`, `Maps JavaScript API`, `Places API`

## Meeting Guide App

AA Mod produces a JSON file that can be used by the [Meeting Guide](https://www.aa.org/meeting-guide-app) phone application.

This file will be available at: https://yourdomain.tld/meeting-times.json

Connecting your meeting information to this application requires filling out a [connection form](https://meetingguide.helpdocs.io/article/jsydw3bxw8-connection-form). Where it asks for ``Site Sharing Key``, the web address of ``meeting-times.json`` should be provided.