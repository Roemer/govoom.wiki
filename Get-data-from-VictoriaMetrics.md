Here is some code that helps fetching data from VictoriaMetrics:

```go
var victoriaMetricsUrl = "<yourVictoriaMetricsUrl>"

type VictoriaMetricsQueryResult struct {
	Status string                   `json:"status"`
	Data   VictoriaMetricsQueryData `json:"data"`
}

type VictoriaMetricsQueryData struct {
	ResultType string                           `json:"resultType"`
	Result     []VictoriaMetricsQueryDataResult `json:"result"`
}

type VictoriaMetricsQueryDataResult struct {
	Value []interface{} `json:"value"`
}

func getVictoriaMetricsValue(query string, queryDate time.Time) (string, error) {
	url := fmt.Sprintf("%s/api/v1/query?query=%s", victoriaMetricsUrl, url.QueryEscape(query))
	if !queryDate.IsZero() {
		url += fmt.Sprintf("&time=%s", queryDate.Format("2006-01-02T15:04:05.000Z"))
	}

	req, err := http.NewRequestWithContext(context.Background(), http.MethodGet, url, nil)
	if err != nil {
		return "", err
	}

	resp, err := http.DefaultClient.Do(req)
	if err != nil {
		return "", err
	}
	defer resp.Body.Close()

	var data VictoriaMetricsQueryResult
	err = json.NewDecoder(resp.Body).Decode(&data)
	if err != nil {
		return "", err
	}

	return data.Data.Result[0].Value[1].(string), nil
}
```