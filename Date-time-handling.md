All dates are stored in the database in UTC, so that:
 * Timezone information doesn't have to be stored
 * No sorting issues at date/time discontinuities

Doctrine serialises dates and times into PHP [DateTime](http://php.net/manual/en/class.datetime.php) objects, with the `timezone` field set to UTC.

## Twig
The `date` filter can be used to format DateTimes for output in Twig templates, e.g.:
```twig
{{ show.startAt | date('jS F Y H:i') }}
```

The formatting objects are detailed at http://php.net/manual/en/function.date.php

Twig is configured to automatically convert all DateTimes to "Europe/London" in config.yml, so special timezone handling is generally not required. However this can be overridden by passing the timezone as a second parameter:
```twig
{{ show.startAt | date('jS F Y H:i', 'UTC') }}
```

## Forms
DateTime fields need to be manual configured to convert to/from UTC and the local timezone, e.g.:
```php
$builder->add('start_at', DateTimeType::class, [
                    'date_widget' => 'single_text',
                    'time_widget' => 'single_text',
                    'model_timezone' => 'UTC',
                    'view_timezone' => 'Europe/London',
                ])
```

## Elsewhere
It most situations, it makes sense to leave DateTimes in UTC as long as possible to avoid comparing times from different timezones. However in places where you need to generate user-visible date/times, then the Timezone must be converted manually, e.g.:
```php
$localStartAt = clone $show->getStartAt();
$localStartAt->setTimezone(new \DateTimeZone("Europe/London"));
return $localStartAt->format('H:i Y-m-d');
```

## Time fields
PHP isn't very good at handling time data without an associated date - MySQL time fields are deserialized to a DateTime object with the date fields set to the Unix epoch (1st January 1970). In generally, such situations should be avoided (e.g. by using a datetime field in the database), but use caution where should uses are necessary. Note that midnight on the 1st January 1970 in the UK was actually 11pm UTC (https://en.wikipedia.org/wiki/British_Summer_Time#Periods_of_deviation)..