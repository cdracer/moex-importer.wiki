<a id="MoexImporter"></a>

# MoexImporter

<a id="MoexImporter.MoexImporter"></a>

## MoexImporter Objects

```python
class MoexImporter()
```

Class MoexImporter implements https-queries to MOEX ISS API.
You should to create at least one instance to work with other objects in the package. \     
Base methods allow to get generic information about available engines and markets,
request securities lists and quotes. \     
Quotes requests are wrapped in the MoexSecurity class to improve convenience.

<a id="MoexImporter.MoexImporter.__init__"></a>

#### \_\_init\_\_

```python
def __init__(
        header={
            'user-agent':
            'Mozilla/5.0 (Macintosh; Intel Mac OS X x.y; rv:42.0) Gecko/20100101 Firefox/42.0',
        },
        loadinfo=False)
```

Class constructor initializes base variables and load information about
engines and markets if flag `_loadinfo` is `True`

Parameters
----------
header : dict, optional  
    HTTP-header for all requests to MOEX ISS API.  
loadinfo: boolean, optional  
    If `True`, engines and markets lists are requested from MOEX ISS. You may get
    this information later with methods getEngines and getMarkets.

<a id="MoexImporter.MoexImporter.getEngines"></a>

#### getEngines

```python
def getEngines()
```

Returns the list of engines.

Returns
-------
array_like
    List of engines.

<a id="MoexImporter.MoexImporter.getMarkets"></a>

#### getMarkets

```python
def getMarkets(engine)
```

Returns the list of markets.

Parameters
----------
engine: str
    The engine string identifier to get markets list.

Returns
-------
array_like
    List of markets for the specific `engine`.

<a id="MoexImporter.MoexImporter.getSecurity"></a>

#### getSecurity

```python
def getSecurity(seccode)
```

Returns the specific data for the security.

Parameters
----------
seccode: str  
    Security ticker.

Returns
-------
array_like  
    List of specific data for `seccode`.

<a id="MoexImporter.MoexImporter.searchForSecurity"></a>

#### searchForSecurity

```python
def searchForSecurity(secpart)
```

Returns the list of all securities with the specific `secpart` of the name or ticker.

Parameters
----------
secpart: str  
    Part of the security name or ticker.

Returns
-------
array_like  
    List of securities.

<a id="MoexImporter.MoexImporter.searchForSecurityTraded"></a>

#### searchForSecurityTraded

```python
def searchForSecurityTraded(secpart)
```

Returns the list of traded securities with the specific `secpart` of the name or ticker.

Parameters
----------
secpart: str  
    Part of the security name or ticker.

Returns
-------
array_like  
    List of securities.

<a id="MoexImporter.MoexImporter.searchForSecurityNonTraded"></a>

#### searchForSecurityNonTraded

```python
def searchForSecurityNonTraded(secpart)
```

Returns the list of non-traded securities with the specific `secpart` of the name or ticker.

Parameters
----------
secpart: str  
    Part of the security name or ticker.

Returns
-------
array_like  
    List of securities.

<a id="MoexImporter.MoexImporter.getSecuritiesAll"></a>

#### getSecuritiesAll

```python
def getSecuritiesAll()
```

Returns the list of all securities.

Returns
-------
array_like
    List of securities.

<a id="MoexImporter.MoexImporter.getSecuritiesAllTraded"></a>

#### getSecuritiesAllTraded

```python
def getSecuritiesAllTraded()
```

Returns the list of traded securities.

Returns
-------
array_like
    List of securities.

<a id="MoexImporter.MoexImporter.getSecuritiesAllNonTraded"></a>

#### getSecuritiesAllNonTraded

```python
def getSecuritiesAllNonTraded()
```

Returns the list of non-traded securities.

Returns
-------
array_like
    List of securities.

<a id="MoexImporter.MoexImporter.getBondsAll"></a>

#### getBondsAll

```python
def getBondsAll()
```

Returns the list of all local bonds.

Returns
-------
array_like
    List of securities.

<a id="MoexImporter.MoexImporter.getBondsAllTraded"></a>

#### getBondsAllTraded

```python
def getBondsAllTraded()
```

Returns the list of all traded local bonds.

Returns
-------
array_like
    List of securities.

<a id="MoexImporter.MoexImporter.getBondsAllNonTraded"></a>

#### getBondsAllNonTraded

```python
def getBondsAllNonTraded()
```

Returns the list of all non-traded local bonds.

Returns
-------
array_like
    List of securities.

<a id="MoexImporter.MoexImporter.getSharesAll"></a>

#### getSharesAll

```python
def getSharesAll()
```

Returns the list of all local shares.

Returns
-------
array_like
    List of securities.

<a id="MoexImporter.MoexImporter.getSharesAllTraded"></a>

#### getSharesAllTraded

```python
def getSharesAllTraded()
```

Returns the list of all traded local shares.

Returns
-------
array_like
    List of securities.

<a id="MoexImporter.MoexImporter.getSharesAllNonTraded"></a>

#### getSharesAllNonTraded

```python
def getSharesAllNonTraded()
```

Returns the list of all non-traded local shares.

Returns
-------
array_like
    List of securities.

<a id="MoexImporter.MoexImporter.getHistoryQuotes"></a>

#### getHistoryQuotes

```python
def getHistoryQuotes(engine, market, board, seccode, dtfrom, dttill, tsession,
                     start)
```

Returns quotes for the specific security.

Parameters
----------
engine: str
    Specify engine for quotes.
market: str
    Specify market for quotes.
board: str
    Specify board for quotes.
seccode: str
    Security ticker.
dtfrom: date
    Left bound of daterange for quotes.
dttill: date
    Right bound of daterange for quotes.
tsession: MoexSessions
    Specify trading session for quotes.
start: int
    Specify cursor for query. MOEX ISS returns only
    limited number of quotes per request. You have to
    shift the cursor to get the next portion.

Returns
-------
array_like
    List of quotes.

<a id="MoexImporter.MoexImporter.getCandles"></a>

#### getCandles

```python
def getCandles(engine, market, board, seccode, dtfrom, dttill, start,
               candleperiod)
```

Returns candles for the specific security.

Parameters
----------
engine: str
    Specify engine for quotes.
market: str
    Specify market for quotes.
board: str
    Specify board for quotes.
seccode: str
    Security ticker.
dtfrom: date
    Left bound of daterange for quotes.
dttill: date
    Right bound of daterange for quotes.
start: int
    Specify cursor for query. MOEX ISS returns only
    limited number of quotes per request. You have to
    shift the cursor to get the next portion.
candleperiod: MoexCandlePeriods
    Period for candle.

Returns
-------
array_like
    List of quotes.

<a id="MoexSecurity"></a>

# MoexSecurity

<a id="MoexSecurity.MoexSecurity"></a>

## MoexSecurity Objects

```python
class MoexSecurity()
```

Class MoexSecurity implements methods to
store and request security-specific information.

Instance of MoexImporter should be created
before.

<a id="MoexSecurity.MoexSecurity.__init__"></a>

#### \_\_init\_\_

```python
def __init__(seccode, mi)
```

Class constructor initializes base variables
and loads security-specific information from
MOEX ISS.

Parameters
----------
seccode: str
    Security ticker from MOEX.
mi: MoexImporter
    The object of MoexImporter that was
    created before. You can't use the class
    without this object.

<a id="MoexSecurity.MoexSecurity.getHistoryQuotesAsDataFrame"></a>

#### getHistoryQuotesAsDataFrame

```python
def getHistoryQuotesAsDataFrame(dtfrom,
                                dttill,
                                board=None,
                                ts=MoexSessions.MainSession)
```

Returns quotes for the security as a pandas dataframe.

Parameters
----------
dtfrom: date
    The left bound of the range to request quotes.
dttill: date
    The right bound of the range to request quotes.
board: str, optional
    Request quotes for the specific board. The primary board
    is used if the parameter is ommited. You can check
    class attribute `boards` to get all available boards.
ts: MoexSessions, optional
    Request quotes for the specific session. The main session
    is used if the parameter is ommited.

Returns
--------
pd.DataFrame
    Quotes as pandas dataframe.  
    Columns:  
    'TRADEDATE' - date of the quote,  
    'OPEN' - open price,  
    'HIGH' - high price,  
    'LOW' - low price,  
    'CLOSE' - last price,  
    'YIELD' - yield to maturity, may be None for non-bonds,  
    'DURATION' - duration in days, may be None for non-bonds,  
    'VALUE' - trading value in rubles,  
    'QUANTITY' - trading value in securities.

<a id="MoexSecurity.MoexSecurity.getHistoryQuotesAsArray"></a>

#### getHistoryQuotesAsArray

```python
def getHistoryQuotesAsArray(dtfrom,
                            dttill,
                            board=None,
                            ts=MoexSessions.MainSession)
```

Returns quotes for the security as an array of dicts.

Parameters
----------
dtfrom: date
    The left bound of the range to request quotes.
dttill: date
    The right bound of the range to request quotes.
board: str, optional
    Request quotes for the specific board. The primary board
    is used if the parameter is ommited. You can check
    class attribute `boards` to get all available boards.
ts: MoexSessions, optional
    Request quotes for the specific session. The main session
    is used if the parameter is ommited.

Returns
--------
array_like
    Quotes as an array of dicts.  
    Dict keys:  
    'TRADEDATE' - date of the quote,  
    'OPEN' - open price,  
    'HIGH' - high price,  
    'LOW' - low price,  
    'CLOSE' - last price,  
    'YIELD' - yield to maturity, may be None for non-bonds,  
    'DURATION' - duration in days, may be None for non-bonds,  
    'VALUE' - trading value in rubles,  
    'QUANTITY' - trading value in securities.

<a id="MoexSecurity.MoexSecurity.getCandleQuotesAsDataFrame"></a>

#### getCandleQuotesAsDataFrame

```python
def getCandleQuotesAsDataFrame(dtfrom,
                               dttill,
                               board=None,
                               interval=MoexCandlePeriods.Period1Day)
```

Returns candles for the security as a pandas dataframe.

Parameters
----------
dtfrom: date  
    The left bound of the range to request quotes.  
dttill: date  
    The right bound of the range to request quotes.  
board: str, optional  
    Request quotes for the specific board. The primary board
    is used if the parameter is ommited. You can check
    class attribute `boards` to get all available boards.  
interval: MoexCandlePeriods, optional  
    Request candles for the specified period. Default is 1 day.  

Returns
--------
pd.DataFrame
    Candles as pandas dataframe.
    Columns:
    'begin' - begin time of the candle,
    'end' - end time of the candle,
    'open' - open price,
    'high' - high price,
    'low' - low price,
    'close' - last price,
    'value' - trading value in rubles,
    'quantity' - trading value in securities.

<a id="MoexSecurity.MoexSecurity.getCandleQuotesAsArray"></a>

#### getCandleQuotesAsArray

```python
def getCandleQuotesAsArray(dtfrom,
                           dttill,
                           board=None,
                           interval=MoexCandlePeriods.Period1Day)
```

Returns quotes for the security as an array of dicts.

Parameters
----------
dtfrom: date
    The left bound of the range to request quotes.
dttill: date
    The right bound of the range to request quotes.
board: str, optional
    Request quotes for the specific board. The primary board
    is used if the parameter is ommited. You can check
    class attribute `boards` to get all available boards.
interval: MoexCandlePeriods, optional
    Request candles for the specified period. Default is 1 day.

Returns
--------
array_like
    Candles as an array of dicts.
    Dict keys:
    'begin' - begin time of the candle,
    'end' - end time of the candle,
    'open' - open price,
    'high' - high price,
    'low' - low price,
    'close' - last price,
    'value' - trading value in rubles,
    'quantity' - trading value in securities.

<a id="MoexCandlePeriods"></a>

# MoexCandlePeriods

<a id="MoexCandlePeriods.MoexCandlePeriods"></a>

## MoexCandlePeriods Objects

```python
class MoexCandlePeriods(IntEnum)
```

Enum of candle periods.

<a id="MoexCandlePeriods.MoexCandlePeriods.Period1Min"></a>

#### Period1Min

Period for 1 minute candles.

<a id="MoexCandlePeriods.MoexCandlePeriods.Period10Min"></a>

#### Period10Min

Period for 10 minutes candles.

<a id="MoexCandlePeriods.MoexCandlePeriods.Period1Hour"></a>

#### Period1Hour

Period for 1 hour candles.

<a id="MoexCandlePeriods.MoexCandlePeriods.Period1Day"></a>

#### Period1Day

Period for 1 day candles.

<a id="MoexCandlePeriods.MoexCandlePeriods.Period1Week"></a>

#### Period1Week

Period for 1 week candles.

<a id="MoexCandlePeriods.MoexCandlePeriods.Period1Month"></a>

#### Period1Month

Period for 1 month candles.

<a id="MoexCandlePeriods.MoexCandlePeriods.Period1Quarter"></a>

#### Period1Quarter

Period for 1 quarter candles.

<a id="MoexSessions"></a>

# MoexSessions

<a id="MoexSessions.MoexSessions"></a>

## MoexSessions Objects

```python
class MoexSessions(IntEnum)
```

Enum for MOEX sessions. Not applicable to all instruments.

<a id="MoexSessions.MoexSessions.MorningSession"></a>

#### MorningSession

Morning trading session.

<a id="MoexSessions.MoexSessions.MainSession"></a>

#### MainSession

Main trading session.

<a id="MoexSessions.MoexSessions.EveningSession"></a>

#### EveningSession

Evening tradning session.

<a id="MoexSessions.MoexSessions.TotalSessions"></a>

#### TotalSessions

Data for all sessions.

