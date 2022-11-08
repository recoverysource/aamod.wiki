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
 4. Fork [this repository](https://github.com/siouxfallsaa/website-template) and 
   give it a meaningful name (such as your domain)
 5. Go to the "Actions" tab in your repository and enable workflows (the workflow auto-builds your site)
 6. Copy ``example-config.yaml`` to ``config.yaml`` and update it as appropriate
   (see [sfaa](https://github.com/siouxfallsaa/siouxfallsaa.org/blob/master/config.yaml)
   for live example)
 7. Copy ``content/example-contact.md`` to ``content/contact.md`` and update as appropriate
 8. Update ``static/CNAME`` with your domain
 9. Update local meeting information in ``data/meetings.yaml``
   Note: This can be [broken down](https://github.com/siouxfallsaa/siouxfallsaa.org/tree/master/data/meetings) to file-per-meeting
10. Wait for a successful build and deploy of your website
11. Open the `Settings` page of your repository then go to `Pages` and set `Source` to `Branch[gh-pages]`
12. Wait for DNS to propagate and verify DNS check in `Settings>Pages` passes
13. Check `Enforce HTTPS`
14. Add https://yourdomain.tld/meeting-times.json to
   the [Meeting Guide database](https://meetingguide.helpdocs.io/article/jsydw3bxw8-connection-form)
15. Introduce the website to your local groups!

## Google Maps

In order to display an interactive map along with meeting lists, a Google Maps API Key is required.
Google provides documentation to [get this API Key](https://developers.google.com/maps/documentation/embed/get-api-key).

The two settings that matter are:

- Application restrictions: `*<domain>/*`
- API restrictions: `Maps Embed API`, `Maps JavaScript API`, `Places API`