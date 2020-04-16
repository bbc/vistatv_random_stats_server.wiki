````This is companion code to the [VistaTV Live Dashboard](https://github.com/bbcrd/vistatv_live_dashboard) which demonstrates its functionality using random data.

This Stats Server does four things:
* gets the initial list of channels - 'discovery'
* gets an initial set of data - 'overview'
* gets historical data - 'historical'
* communicates with and responds to the live dashboard code via tcp, streaming data to it on demand

'discovery' comes from ``lib/discovery.rb`` and is a hard-coded list of identifiers

'overview' and 'historical' are random / hard-coded in this implementation, and are visible as part of the stats web server (``lib/web_server.rb``) - e.g.

``http://localhost:8083/discovery.json``

``http://localhost:8083/latest.json``

``http://localhost:8083/bbc_radio_one/historical.json``

and which then get passed to the [VistaTV Live Dashboard](https://github.com/bbcrd/vistatv_live_dashboard) web server.

The TCP code is a separate server (``lib/stats_server.rb``) which responds to the protocol described [here](https://github.com/bbcrd/vistatv_live_dashboard/wiki/VistaTV-APIs-and-Protocols#stats-protocol) using ``lib/stats_connection.rb``.

On receiving an overview query, the Stats Server repeats the query at a timed interval and sends the resulting data over the TCP port. The time interval is specified in ``lib/controller.rb``.

## Running the code

    git clone https://github.com/bbcrd/vistatv_live_dashboard.git
    cd vistatv_live_dashboard
    bundle install
    cp config/config.yml.example config/config.yml
    bower install
    foreman start

(this runs the stats web server and the stats TCP server)

and separately

    git clone https://github.com/bbcrd/vistatv_random_stats_server.git
    cd vistatv_random_stats_server
    bundle install
    cp config/config.yml.example config/config.yml
    foreman start

(this runs a web server, which is the one you'll actually point your browser at)

The stats_server and web_server need to be on the ports specified in ``config/config.yml`` in [VistaTV Live Dashboard](https://github.com/bbcrd/vistatv_live_dashboard) (these are specified in the equivalent file in vistatv_random_stats_server)

The vistatv_live_dashboard ``config/config.yml`` must have (some of) the same channels in it as ``vistatv_random_stats_server/lib/discovery.rb``

If you run both vistatv_random_stats_server and vistatv_live_dashboard and go to 

http://localhost:5000 

you should see circles (with no images - see ``vistatv_live_dashboard/config/config.yml`` for specifying those) and a list, which will update every 10 seconds (change the times in ``vistatv_random_stats_server/lib/controller.rb``). 

Click on a circle or a title to see the last hour of data, and click on a green or red mark to see more information ('flux' etc - see the [data formats](https://github.com/bbcrd/vistatv_live_dashboard/wiki/VistaTV-APIs-and-Protocols). The barchart also updates in place over time. 

All the data is random (and the flux and programme titles are static) but it should be reasonably simple to hook up storm output to the system, replacing the random output in ``lib/overview.rb`` and ``lib/historical.rb`` with a database connection (or even a flat file that changes)

Via a browser you can also see

All the channels:

``http://localhost:5000/discovery.json`` 

The latest data from chosen channels (as specified in ``vistatv_random_stats_server/config/config.yml`` "initial_services:" or via the services panel):

``http://localhost:5000/latest.json``

The last hour of data at one minute intervals for the specified channels:

``http://localhost:5000/bbc_radio_one/historical.json`` 