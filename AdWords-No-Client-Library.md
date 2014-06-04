# Introduction

We do a lot of work in our [Client Libraries](https://developers.google.com/adwords/api/docs/clientlibraries) to make them as easy to use as possible. However, sometimes you may prefer to implement your own solution.

This is a quick guide to help you with using the AdWords API in Ruby when you choose not to use the existing libraries.

# Dependencies

The first thing you'll need is a SOAP library. For all the workarounds that are required (more on that later), **soap4r** is still one of the best options. A simple

    % gem install soap4r

should do the trick.

**httpclient** is also necessary, but the default version included with Ruby should work out of the box.

# Authentication

You will need to authenticate using OAuth 2.0 by adding an HTTP header. You can get an access token following the steps on our [OAuth 2.0 Guide](https://developers.google.com/accounts/docs/OAuth2InstalledApp#handlingtheresponse). These steps show how to set up the HTTP request in order to get the correct response, not using our client library. Unfortunately, using soap4r, you may need to manually patch the library a bit to add the HTTP headers.

The HTTP header to authenticate with OAuth 2.0 will be of the form:

    Authorization: Bearer [access_token]

The old method of authenticating using an AuthToken with ClientLogin is deprecated.

# Service headers

Other identifying details, aside from the access token, are still specified in SOAP headers, so it's crucial that you are able to specify these. **soap4r** handles this with the SOAP::Header::SimpleHeader class: by deriving a subclass and overloading *on_simple_outbound*, you can specify your own request headers. Here's an example class that you can modify to suit your needs:


    require 'rubygems'
    gem 'soap4r'
    require 'soap/header/simplehandler'
    
    class ExampleHeaderHandler < SOAP::Header::SimpleHandler
    
      def initialize(namespace, user_agent, developer_token,
          client_customer_id)
        super(XSD::QName.new(namespace, 'RequestHeader'))
        @user_agent = user_agent
        @developer_token = developer_token
        @client_customer_id = client_customer_id
      end
    
      def on_simple_outbound
        ns = 'https://adwords.google.com/api/adwords/cm/v201306'
        header = SOAP::SOAPElement.new(nil)
        user_agent = SOAP::SOAPElement.new(XSD::QName.new(ns, 'userAgent'),
            @user_agent)
        dev_token = SOAP::SOAPElement.new(XSD::QName.new(ns, 'developerToken'),
            @developer_token)
        client_customer_id = SOAP::SOAPElement.new(XSD::QName.new(ns, 'clientCustomerId'),
             @client_customer_id)
        header.add(user_agent)
        header.add(dev_token)
        header.add(client_customer_id)
        return header
      end
    end

It takes several parameters, most of which you should recognize (*auth_token* would be the authentication token from the previous step and *user_agent*, *developer_token* and *client_customer_id* are AdWords login credentials. 

*namespace*, however, is trickier; this is the namespace for the specific service you're calling. For most services, this would be *https://adwords.google.com/api/adwords/cm/v201402*, but the *ManagedCustomerService*, for example, uses *https://adwords.google.com/api/adwords/mcm/v201402*. In order to check which namespace to use for the specific service you're invoking, check the *Namespace* entry in the [service's documentation page](https://developers.google.com/adwords/api/docs/reference/latest/ManagedCustomerService).

# Calling a service

There are two options for calling a web service with **soap4r**: reading the WSDL at runtime, or generating Ruby classes from the WSDL and using those. Here we'll take the first, since it's the simplest, and the one least likely to require patching to the **soap4r** library.

    require 'soap/wsdlDriver'
    wsdl = 'https://adwords.google.com/api/adwords/cm/v201306/CampaignService?wsdl'
    campaign_service = SOAP::WSDLDriverFactory.new(wsdl).create_rpc_driver

This will generate the driver for you. You'll then need to add your header handler to it:

    header_handler = ExampleHeaderHandler.new(namespace, auth_token, 
        'test_useragent', dev_token, client_customer_id)
    campaign_service.headerhandler << header_handler

To retrieve a specific campaign, for example, you'd do:

    selector = {
      :ids => [ campaign_id ]
    }
    response = campaign_service.get(:selector => selector)
    campaign = response.rval.entries.first

Note: Some services require typed objects in certain requests. An example of this is the *AdGroupService*, where bidding requires a typed object, like an instance of *ManualCPCAdGroupBids*. In order to get this to work, you'll need to create a SOAPElement object and add an *xsi:type* property to it:

    # Create new ad group structure.
    bids_element = SOAP::SOAPElement.new(
        SOAP::SOAPElement.to_qname('bids', namespace))
    keyword_max_cpc = {
      :amount => {
        :microAmount => 10000000
      }
    }
    keyword_max_cpc_element = SOAP::SOAPElement.from_obj(keyword_max_cpc, namespace)
    keyword_max_cpc_element.elename =
        SOAP::SOAPElement.to_qname('bid', namespace)
    keyword_max_cpc_element.extraattr['xsi:type'] =
        SOAP::SOAPElement.to_qname('CpcBid', namespace)
    bids_element.add(keyword_max_cpc_element)
    
    operation = {
      :operand => {
        :name => 'Sample Ad Group - %s' % Time.new,
        :status => 'ENABLED',
        :campaignId => campaign_id,
        :biddingStrategyConfiguration => {
          :bids => bids_element
        }
      },
      :operator => 'ADD'
    }
    
    # Add ad group.
    response = ad_group_service.mutate(:operations => [operation])
    ad_groups = response.rval.value
