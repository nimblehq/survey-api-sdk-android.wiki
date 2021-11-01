## Network
- Build in with [Retrofit 2](https://square.github.io/retrofit/) and [OkHttp 3](https://square.github.io/okhttp/)
- Using [Moshi](https://github.com/square/moshi/) as Adapter converter
- Support both [JSON API](https://jsonapi.org/) and [JSON Standard](https://www.json.org/)

## Api Request
- `SurveyApi` is a `gateway` to send the request in `background` and get the `result` in `foreground`.
- All the requests must extend from `BaseRequest`, which supports credential information (clientId and clientSecret) included.
- Token information will be handled by `TokenInterceptor`.
- Currently, the token and credential information will be getting outside and set them back to the SDK before use.

## Response
- The response is returned in a call back function in the `foreground`, containing the result of the request.
- Data of the result is mapped corresponding to the model that can be consumed outside.
- Browsing [this](https://documenter.getpostman.com/view/11835486/T1LJjTqj#2dd12ea2-3ecb-46d5-a48b-64256346e4e1) to get detail of the response.