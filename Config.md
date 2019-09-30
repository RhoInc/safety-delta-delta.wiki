The most straightforward way to customize a Delta-Delta Plot is by using a configuration object whose properties describe the chart's behavior and appearance. Since the Safety Delta Delta plot is a Webcharts `chart` object, many default Webcharts settings are set in the default configuration as [described below](#webcharts-settings). Refer to the [Webcharts documentation](https://github.com/RhoInc/Webcharts/wiki/Chart-Configuration) for more details on these settings.

In addition to the standard Webcharts settings several custom settings not available in the base Webcharts library have been added  to facilitate data mapping and other custom functionality. These custom settings are described in detail below. All defaults can be overwritten by users.

# Renderer-specific settings
The sections below describe each safety-shift-plot setting as of version 2.1.0.

## settings.id_col
`string`

unique identifier variable name

**default:** `"USUBJID"`



## settings.visit_col
`string`

visit variable name

**default:** `"VISIT"`

## settings.visitn_col
`string`

numeric visit variable name

**default:** `"VISITNUM"`

## settings.baseline_visits
`array` of `number`

Baseline visit(s) used in the delta-delta calculation. Must be values from `settings.visitn_col` If more than one visit is provided, then `settings.summary_stat` is used to create a summary value.  

**default:** automatically set the first visit (per `settings.visitn_col`)

## settings.post_visits
`array` of `number`

Post-baseline visit(s) used in the delta-delta calculation. Must be values from `settings.visitn_col` If more than one visit is provided, then `settings.summary_stat` is used to create a summary value.  

**default:** automatically set the last visit (per `settings.visitn_col`)

## settings.measure_col
`string`

measure variable name

**default:** `"TEST"`

## settings.x_measure
`string`

The measure to be used for the x-axis delta-delta calculation. Must be a value of the `settings.measure_value` column

**default:** `null` (automatically set to the 1st value found in the raw data)

## settings.y_measure
`string`

See `settings.x_measure`

**default:** `null` (automatically set to the 2nd value found in the raw data)


## settings.filters
`array`

an array of filter variables and associated metadata

**default:** none

### settings.filters[].value_col
`string`

Variable Name

**default:** none

### settings.filters[].label
`string`

Variable Label

**default:** none

# Webcharts settings
The object below contains each Webcharts setting as of version 2.1.0.

```
{
    x: {
        column: 'shiftx',
        type: 'linear',
        label: 'Baseline Value',
        format: '0.2f'
    },
    y: {
        column: 'shifty',
        type: 'linear',
        label: 'Comparison Value',
        behavior: 'flex',
        format: '0.2f'
    },
    marks: [
        {
            type: 'circle',
            per: ['key'],
            radius: 4,
            attributes: {
                'stroke-width': 0.5,
                'fill-opacity': 0.8
            },
            tooltip:
                'Subject ID: [key]\nBaseline: [shiftx]\nComparison: [shifty]\nChange: [chg]\nPercent Change: [pchg]'
        }
    ],
    gridlines: 'xy',
    resizable: false,
    margin: { right: 25, top: 25 },
    aspect: 1
}
```