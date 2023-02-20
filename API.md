## API end points

They all use https:// and GET and all but the attachment return JSON.

These have no arguments

/toronto-bids/api/types => [{id:int, type:string}]

/toronto-bids/api/commodities => [{id:int, commodity:string}]

/toronto-bids/api/commodity_types => [{id:int, commodity_id:int, commodity_type:string}]

/toronto-bids/api/divisions => [{id:int,division:string}]

/toronto-bids/api/buyers => [{id:int, name:string}]

All the arguments for list are optional

/toronto-bids/api/documents (call_number=string, type=string, division=string, commodity=string, commodity_type=string, division=string, posting_date_after=string, posting_date_before=string, closing_date_after=string, closing_date_before=string, buyer=string, search_text=string, limit=int, offset=int) => [{id:int, type:string, call_number:string, commodity:string, commodity_type:string, short_description:string, posting_date:yyyy/mm/dd, closing_date:yyyy/mm/dd, site_meeting:string, [{buyer:string, location:string}]}]

/toronto-bids/api/description (document_id=int) => {description:string}

The limit and offset arguments are optional.

/toronto-bids/api/attachments(document_it=int, limit=int, offset=int) [{title:string, url:string}]}

The attachment URL is designed to be an href target in a link. This is the format of the url field in the attachments payload.

/toronto-bids/api/attachment/_document_id_/_filename_


