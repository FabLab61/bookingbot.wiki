# Description
Encapsulates work with family of date objects (`DateTime`, `DateTime::Duration`, `DateTime::Span` and `DateTime::SpanSet`).

# API
#### `set_default_timezone(timezone): undef` _static_
Sets timezone that will be used for new instances by default.
* `timezone` - either a string or a [`DateTime::TimeZone`](http://search.cpan.org/~drolsky/DateTime-TimeZone-2.09/lib/DateTime/TimeZone.pm) object.

#### `new(timezone): object`
Returns module instance with passed time zone. If `timezone` parameter omitted default time zone used.
* `timezone` - either a string or a [`DateTime::TimeZone`](http://search.cpan.org/~drolsky/DateTime-TimeZone-2.09/lib/DateTime/TimeZone.pm) object.

#### `now(): object`
Returns current time in current time zone. _Dies if time zone is not set._

#### `tomorrow(): object`
Returns next day start time (midnight) in current time zone. _Dies if time zone is not set._

#### `epoch(unixtime): object`
Returns `DateTime` object built from unix time with time zone set to current. _Dies if time zone is not set._
* `unixtime` - number of seconds since 1 January 1970.

#### `cmp(left, right): number`
Shortcut for [`DateTime->compare(left, right)`](http://search.cpan.org/~drolsky/DateTime-1.42/lib/DateTime.pm#DateTime->compare(_$dt1,_$dt2_),_DateTime->compare_ignore_floating(_$dt1,_$dt2_)).
* `left` - `DateTime` object.
* `right` - `DateTime` object.

#### `parse(inputstr): object`
Parses input string with [`Date::Parse->str2time`](http://search.cpan.org/~gbarr/TimeDate-2.30/lib/Date/Parse.pm) function and returns `DateTime` from resulting value. Returns `undef` if parsing fails.
* `inputstr` - string contains date and time.

#### `parse_rfc3339(inputstr): object`
Parses input string with [`DateTime::Format::RFC3339->parse_datetime`](http://search.cpan.org/~ikegami/DateTime-Format-RFC3339-v1.2.0/lib/DateTime/Format/RFC3339.pm), sets current time zone to result and returns it. _Dies if time zone is not set._
* `inputstr` - string contains date and time in [RFC3339](https://en.wikipedia.org/wiki/RFC_3339) format.

#### `dur(params): object`
Shortcut for [`DateTime::Duration->new(params)`](http://search.cpan.org/~drolsky/DateTime-1.42/lib/DateTime/Duration.pm).
* `params` - hash of parameters for `DateTime::Duration->new`.

#### `durcmp(left, right, start): number`
Shortcut for [`DateTime::Duration->compare(left, right, start)`](http://search.cpan.org/~drolsky/DateTime-1.42/lib/DateTime/Duration.pm#DateTime::Duration->compare(_$duration1,_$duration2,_$base_datetime_)).
* `left` - `DateTime::Duration` object.
* `right` - `DateTime::Duration` object.
* `start` - `DateTime` object.

#### `rfc3339(datetime): string`
Returns string with `DateTime` object in [RFC3339](https://en.wikipedia.org/wiki/RFC_3339) format. Shortcut for [`DateTime::Format::RFC3339->format_datetime`](http://search.cpan.org/~ikegami/DateTime-Format-RFC3339-v1.2.0/lib/DateTime/Format/RFC3339.pm).
* `datetime` - `DateTime` object.

#### `span_d(datetime, data): object`
Returns `DateTime::Duration` object created from `DateTime` and duration. Creates `DateTime::Duration` from data if it is not blessed object.
* `datetime` - `DateTime` object.
* `data` - `DateTime::Duration' object or hash for `DateTime::Duration->new'.

#### `span_se(start, end): object`
Shortcut for [`DateTime::Span->from_datetimes(start => start, before => end)`](http://search.cpan.org/~fglock/DateTime-Set-0.3900/lib/DateTime/Span.pm).
* `start` - `DateTime` object.
* `end` - `DateTime` object.

#### `spanset(spans): object`
Shortcut for [`DateTime::SpanSet->from_spans(spans)`](http://search.cpan.org/~fglock/DateTime-Set-0.3900/lib/DateTime/SpanSet.pm).
* `spans` - reference to array of `DateTime::Span` objects.

# Tests
No tests.