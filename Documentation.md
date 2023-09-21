<a id="moeximporter"></a>

# moeximporter

<a id="moeximporter.MoexImporter"></a>

## MoexImporter Objects

```python
class MoexImporter()
```

Class MoexImporter implements https-queries to MOEX ISS API.
You should to create at least one instance to work wirh other objects in the package.

Base methods allow to get generic information about available engines and markets,
request securities lists and quotes.

Quotes requests are wrapped in the MoexSecurity class to improve convenience.

<a id="moeximporter.MoexImporter.__init__"></a>

#### \_\_init\_\_

```python
def __init__(
        _header={
            'user-agent':
            'Mozilla/5.0 (Macintosh; Intel Mac OS X x.y; rv:42.0) Gecko/20100101 Firefox/42.0',
        },
        _loadinfo=False)
```

Class constructor initializes base variables and load information about
engines and markets if flag `_loadinfo` is `True`

Parameters
----------
_header : dict, optional
    HTTP-header for all requests to MOEX ISS API.
_loadinfo: boolean, optional
    If True, engines and markets lists are requested from MOEX ISS. You may get
    this information later with methods getEngines and getMarkets.

<a id="moeximporter.MoexImporter.getEngines"></a>

#### getEngines

```python
def getEngines()
```

Returns the list of engines.

Returns
-------
array_like
    List of engines.

<a id="moeximporter.MoexImporter.getMarkets"></a>

#### getMarkets

```python
def getMarkets(_engine)
```

Returns the list of markets.

Parameters
----------
_engine: str
    The engine string identifier to get markets list.

Returns
-------
array_like
    List of markets for the specific _engine.

<a id="moeximporter.MoexImporter.getSecurity"></a>

#### getSecurity

```python
def getSecurity(_seccode)
```

Returns the specific data for the security.

Parameters
----------
_seccode: str
    Security ticker.

Returns
-------
array_like
    List of specific data for `_seccode`.

<a id="moeximporter.MoexImporter.searchForSecurity"></a>

#### searchForSecurity

```python
def searchForSecurity(_secpart)
```

Returns the list of all securities with the specific `_secpart` of the name or ticker.

Parameters
----------
_secpart: str
    Part of the security name or ticker.

Returns
-------
array_like
    List of securities.

<a id="moeximporter.MoexImporter.searchForSecurityTraded"></a>

#### searchForSecurityTraded

```python
def searchForSecurityTraded(_secpart)
```

Returns the list of traded securities with the specific `_secpart` of the name or ticker.

Parameters
----------
_secpart: str
    Part of the security name or ticker.

Returns
-------
array_like
    List of securities.

<a id="moeximporter.MoexImporter.searchForSecurityNonTraded"></a>

#### searchForSecurityNonTraded

```python
def searchForSecurityNonTraded(_secpart)
```

Returns the list of non-traded securities with the specific `_secpart` of the name or ticker.

Parameters
----------
_secpart: str
    Part of the security name or ticker.

Returns
-------
array_like
    List of securities.

<a id="moeximporter.MoexImporter.getSecuritiesAll"></a>

#### getSecuritiesAll

```python
def getSecuritiesAll()
```

Returns the list of all securities.

Returns
-------
array_like
    List of securities.

<a id="moeximporter.MoexImporter.getSecuritiesAllTraded"></a>

#### getSecuritiesAllTraded

```python
def getSecuritiesAllTraded()
```

Returns the list of traded securities.

Returns
-------
array_like
    List of securities.

<a id="moeximporter.MoexImporter.getSecuritiesAllNonTraded"></a>

#### getSecuritiesAllNonTraded

```python
def getSecuritiesAllNonTraded()
```

Returns the list of non-traded securities.

Returns
-------
array_like
    List of securities.

<a id="moeximporter.MoexImporter.getBondsAll"></a>

#### getBondsAll

```python
def getBondsAll()
```

Returns the list of all local bonds.

Returns
-------
array_like
    List of securities.

<a id="moeximporter.MoexImporter.getBondsAllTraded"></a>

#### getBondsAllTraded

```python
def getBondsAllTraded()
```

Returns the list of all traded local bonds.

Returns
-------
array_like
    List of securities.

<a id="moeximporter.MoexImporter.getBondsAllNonTraded"></a>

#### getBondsAllNonTraded

```python
def getBondsAllNonTraded()
```

Returns the list of all non-traded local bonds.

Returns
-------
array_like
    List of securities.

<a id="moeximporter.MoexImporter.getSharesAll"></a>

#### getSharesAll

```python
def getSharesAll()
```

Returns the list of all local shares.

Returns
-------
array_like
    List of securities.

<a id="moeximporter.MoexImporter.getSharesAllTraded"></a>

#### getSharesAllTraded

```python
def getSharesAllTraded()
```

Returns the list of all traded local shares.

Returns
-------
array_like
    List of securities.

<a id="moeximporter.MoexImporter.getSharesAllNonTraded"></a>

#### getSharesAllNonTraded

```python
def getSharesAllNonTraded()
```

Returns the list of all non-traded local shares.

Returns
-------
array_like
    List of securities.

<a id="moeximporter.MoexImporter.getHistoryQuotes"></a>

#### getHistoryQuotes

```python
def getHistoryQuotes(_engine, _market, _board, _seccode, _from, _till,
                     _tsession, _start)
```

Returns quotes for the specific security.

Parameters
----------
_engine: str
    Specify engine for quotes.
_market: str
    Specify market for quotes.
_board: str
    Specify board for quotes.
_seccode: str
    Security ticker.
_from: date
    Left bound of daterange for quotes.
_till: date
    Right bound of daterange for quotes.
_tsession: MoexSessions
    Specify trading session for quotes.
_start: int
    Specify cursor for query. MOEX ISS returns only
    limited number of quotes per request. You have to
    shift the cursor to get the next portion.

Returns
-------
array_like
    List of quotes.
