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

Batch Job Utils
===============

The BatchJobService in AdWords requires additional HTTP calls above and beyond normal SOAP calls to the service,  so to fully support usage of feature, the Ruby library includes a [BatchJobUtils](https://github.com/googleads/google-api-ads-ruby/blob/master/adwords_api/lib/adwords_api/batch_job_utils.rb) class that includes various helper methods to deal with uploading batch jobs and retrieving results.

You can view two examples in `examples/vXXXXXX/advanced_operations/add_keywords_using_incremental_batch_job.rb` and `examples/vXXXXXX/campaign_management/add_complete_campaigns_using_batch_job.rb`.

To fetch an instance of the batch_job_utils, call:

    # Create the API object however you normally would.
    api = AdWordsApi::Api.new

    # Fetch the batch_job_utils from the API object.
    batch_job_utils = api.batch_job_utils(API_VERSION)

To begin uploading operations, you need an UploadUrl, which is retrieved via the BatchJobService by creating a new BatchJob. Then, you will use the BatchJobUtils to create an [IncrementalUploadHelper](https://github.com/googleads/google-api-ads-ruby/blob/master/adwords_api/lib/adwords_api/incremental_upload_helper.rb):

    incremental_helper = batch_job_utils.start_incremental_upload(upload_url)

From here, you interact with the helper to upload your operations, and the helper interfaces with the batch_job_utils itself. The operations are formatted the same way as they would be for any normal service call, with one exception. You must explicitly define the `:xsi_type` of the operation, since the BatchJobService supports more than one operation type, so it knows what kind of data you're giving it.

    operations = {
      :xsi_type => 'OPERATION_TYPE' # e.g. CampaignOperation
      # Fill this Hash out as you would for any 
      # normal SOAP calls for supported services.
    }
    incremental_helper.upload(operations)

You may continue to call upload any number of times, adding new operations each time. When you are done, pass a second value of `true` to indicate that this is the last set of operations for this batch job.

    incremental_helper.upload(operations, true)

Once you have determined that the batch job is done processing (see either example mentioned above for a demonstration of how to implement a polling scheme to help with this), and you have a DownloadUrl, you can fetch the results using the BatchJobUtils again:

    batch_job_utils.get_job_results(download_url)

You can parse the results as you would any normal service call.