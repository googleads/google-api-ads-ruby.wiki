Report Utils
============

Reporting in AdWords isn't done through a conventional SOAP service, so to ease usage of this feature, the Ruby library includes a [ReportUtils](https://github.com/googleads/google-api-ads-ruby/blob/master/adwords_api/lib/adwords_api/report_utils.rb) class that includes various helper methods to fetch reports from the API.

We've included examples of some ways to use the ReportUtils in the [master/adwords_api/examples/v201509/reporting](https://github.com/googleads/google-api-ads-ruby/tree/master/adwords_api/examples/v201509/reporting) folder of the AdWords gem.

The ReportUtils makes available two methods of specifying your report (XML/Hash and AWQL), and two methods of retrieving the report results (as a string and downloading to a file). There are four methods on the ReportUtils, to support each combination of these options.

`download_report`:
 - Define report as XML/Hash (`report_definition` parameter)
 - Returns result as a string

`download_report_as_file`:
 - Define report as XML/Hash (`report_definition` parameter)
 - Saves result to specified file (`path` parameter)

`download_report_with_awql`:
 - Define report as AWQL string (`report_query` parameter)
 - Returns result as string (`format` parameter)

`download_report_as_file_with_awql`:
 - Define report as AWQL string (`report_query` parameter)
 - Saves results to specified file (`format` parameter, `path` parameter)

For the AWQL methods, the supported values for the `format` parameter can be found on the [AdWords Reporting guide](https://developers.google.com/adwords/api/docs/guides/reporting#download-formats).

Each of these methods also supports an optional `cid` parameter so that you do not have to set up completely new credentials per request to easily run reports across various different customers within your MCC.