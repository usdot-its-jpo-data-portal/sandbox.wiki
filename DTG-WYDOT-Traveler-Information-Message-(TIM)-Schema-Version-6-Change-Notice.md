The Wyoming CV Pilot Traveler Information Message (TIM) data deposits in the [USDOT ITS DataHub Data Sandbox](http://usdot-its-cvpilot-public-data.s3.amazonaws.com/index.html) has been updated to [Schema Version 6](https://github.com/usdot-jpo-ode/jpo-ode/wiki/Schema-Version-6-Change-Notice). To accommodate the new schema, the following changes have been made to the corresponding datasets on [data.transportation.gov](https://data.transportation.gov/) (DTG):

1. WYDOT TIM data prior to December 18, 2018 will remain at its [original location](https://data.transportation.gov/Automobiles/Wyoming-CV-Pilot-Traveler-Information-Message-Samp/2rdx-wgpx) on DTG and remain unchanged. WYDOT TIM data posted after December 18, 2018, will be updated to the [new schema version 6 dataset](https://data.transportation.gov/Automobiles/Wyoming-CV-Pilot-Traveler-Information-Message-Samp/6nxx-nmxk).
2. As before, the raw data are flattened before they get uploaded into DTG. Schema version 6 data included several JSON array fields. For the `travelerDataFrame` and `GeographicalPath` array fields, each json object in the array of the raw data is split into its own row in the DTG dataset. For the other json array fields, the whole array is `stringified` (generated with `json.dumps` command in python) when written to DTG. 

3. The following changes have been made to previously existing columns in the new dataset:
   * metadata_generatedAt (calendar_date) => (text)
   * metadata_receivedAt (calendar_date) => (text)
   * travelerdataframe_frameType (stringified json object) => (text)
   * travelerdataframe_msgId_mutcdCode (stringified json object) => (text)
   * travelerdataframe_closedPath (stringified json object) => (text)
   * travelerdataframe_directionality (stringified json object) => (text)

4. The following columns have been added to the new dataset:
    * metadata_request_rsus (stringified json object)
    * metadata_request_snmp_channel (number)
    * metadata_request_snmp_deliverystart (text)
    * metadata_request_snmp_deliverystop (text)
    * metadata_request_snmp_enable (number)
    * metadata_request_snmp_interval (number)
    * metadata_request_snmp_mode (number)
    * metadata_request_snmp_msgid (number)
    * metadata_request_snmp_rsuid (number)
    * metadata_request_snmp_status (number)
    * travelerdataframe_content_advisory_sequence (stringified json object)
    * travelerdataframe_content_workZone_sequence (stringified json object)
    * travelerdataframe_content_genericSign_sequence (stringified json object)
    * travelerdataframe_content_speedLimit_sequence (stringified json object)
    * travelerdataframe_content_exitService_sequence (stringified json object)

5. Columns in the new dataset is ordered alphabetically 
