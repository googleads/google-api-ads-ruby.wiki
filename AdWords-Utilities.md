Report Utils
============

Reporting in AdWords isn't done through a conventional SOAP service, so to ease usage of this feature, the Ruby library includes a [ReportUtils](https://github.com/googleads/google-api-ads-ruby/blob/master/adwords_api/lib/adwords_api/report_utils.rb) class that includes various helper methods to fetch reports from the API.

We've included examples of some ways to use the ReportUtils in the examples/vXXXXXX/reporting folder of the AdWords gem.

The ReportUtils makes available two methods of specifying your report (XML/Hash and AWQL), and four methods of retrieving the report results (as a string, downloading to a file, as a raw stream of data, or as a helper object which will format the stream of data). There are eight methods on the ReportUtils, to support each combination of these options.

`download_report`:
 - Define report as XML/Hash (`report_definition` parameter)
 - Returns result as a string

`download_report_as_file`:
 - Define report as XML/Hash (`report_definition` parameter)
 - Saves result to specified file (`path` parameter)

`download_report_as_stream`:
  - Define report as XML/Hash (`report_definition` parameter)
  - Streams results as they come in to the given block

`get_stream_helper`:
  - Define report as XML/Hash (`report_definition` parameter)
  - Returns a ReportStream object that will allow you to cleanly stream results line by line

`download_report_with_awql`:
 - Define report as AWQL string (`report_query` parameter)
 - Returns result as string (`format` parameter)

`download_report_as_file_with_awql`:
 - Define report as AWQL string (`report_query` parameter)
 - Saves results to specified file (`format` parameter, `path` parameter)

`download_report_as_stream_with_awql`:
  - Define report as AWQL string (`report_query` paremeter)
  - Streams results as they come in to the given block

`get_stream_helper_with_awql`:
  - Define report as AWQL string (`report_query` paremeter)
  - Returns a ReportStream object that will allow you to cleanly stream results line by line

For the AWQL methods, the supported values for the `format` parameter can be found on the [AdWords Reporting guide](https://developers.google.com/adwords/api/docs/guides/reporting#download-formats).

Each of these methods also supports an optional `cid` parameter so that you do not have to set up completely new credentials per request to easily run reports across various different customers within your MCC.

Currently, the ReportStream returned by the `get_stream_helper` methods only provides a single utility method, which will allow you to stream results line by line. If you have ideas for other ways to break down the stream results that may be useful in this class, please file an issue to request the feature or submit a pull request.