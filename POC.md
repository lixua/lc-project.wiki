Changed to Ebay API. Everything working now Sample website: https://chen-wenbin-webdev.herokuapp.com/project/index.html

－－－－－－－－－－－－－－－－－－－－－－－－－－－－New Edit－－－－－－－－－－－－－－－－－－－－－－－－－－－－－－－－－－－－

Screen_Shot_2017_06_07_at_11_20_15_PM
Working locally, Can't solve it on heroku because this API doesn't support both Jsonp and Cors. The professor just taught proxy server today. Need time to set that up.

Query snippet:

        function getJobId (form_data) {
            return $http.post('https://api.priceapi.com/jobs', form_data)
                .then(function (response) {
                    return response.data
                 })
        }

        function submitRequest(data) {
            return $http.get('https://api.priceapi.com/jobs/' + data.job_id + '?token=' + form_data.token)
                        .then(function (response) {
                            return response.data
                        })
        }

        function wait(ms){
           var start = new Date().getTime();
           var end = start;
           while(end < start + ms) {
             end = new Date().getTime();
          }
        }

        function getJsonData(data) {
            return $http.get('https://api.priceapi.com/products/bulk/' + data.job_id + '.json?token=' + form_data.token)
                        .then(function (response) {
                            return response.data
                        })
        }

    model.getFinalList = getFinalList

    function getFinalList(values) {
        console.log('here')
        form_data = {token: 'CRSZOTSKLJQPKWOIJWYONSQXAPGYMSSXDEJXFRVJWOOHIFYUEUDUADALIZVJZSGZ',
                     country: 'us',
                     source: 'ebay',
                     completeness: 'one_page',
                     key: 'keyword',
                     values: values}
        getJobId(form_data)
            .then(function (data) {
                submitRequest(data)
                    .then(function (data) {
                        wait(13000)
                        getJsonData(data)
                            .then(function (data) {
                                console.log(data)
                                model.products = data.products[0].offers
                            })
                    })
            })
    }
Contact GitHub API Training Shop Blog About
