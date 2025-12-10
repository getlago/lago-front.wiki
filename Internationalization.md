# Internationalization

## Dates

We use the [Luxon](https://moment.github.io/luxon/#/) library to format dates.
However, **we have different timezones in the app** (organization, customer, lago UTC) implying to have timezone format.
By default, the timezone of the app is set to the selected organization timezone so you don't have to deal with it and can just use the Luxon formatter.

```ts
import { DateTime } from "luxon";

DateTime.fromISO("2022-04-13T14:40:26Z").toFormat("LLL. dd, yyyy");
// --> 2022/04/13
```

_Note :_ The default format in the app is `LLL. dd, yyyy`

If you need to use another timezone, you can use the following :

```ts
import { intlFormatDateTime } from "~/core/timezone";

intlFormatDateTime("2022-04-13T14:40:26Z", {
  timezone: TimezoneEnum.TZ_AMERICA_ARGENTINA_BUENOS_AIRES,
});
```

You can pass format options to the `intlFormatDateTime` function that you will find in the same file. The formatting options are all contained in two enums: `DateFormat` and `TimeFormat`

There is also a component that allow to display the date with a tooltip with the same date displayed in different timezone :

<img height="150px" src="images/DateTime.png">

```tsx
import { TimezoneDate } from "~/components/TimezoneDate";
import { TimezoneEnum } from "~/generated/graphql";

const UseTimezone = (date: string, customerTimezone: TimezoneEnum) => {
  <TimezoneDate
    date={date}
    customerTimezone={customerTimezone}
    mainTimezone="organization"
  />;
};
```

## Numbers

You can use the `intlFormatNumber` function from the [~/core/intlFormatNumber](https://github.com/getlago/lago-front/blob/main/src/core/intlFormatNumber.ts) file.

```ts
import { intlFormatNumber } from "~/core/intlFormatNumber";

intlFormatNumber(432222.34, {
  currencyDisplay: "code",
  currency: "USD",
  maximumFractionDigits: 2,
});
// --> USD 432,222.34

intlFormatNumber(432222, {
  currencyDisplay: "code",
  currency: "USD",
  minimumFractionDigits: 3,
});
// --> USD 4,322.220 as default format is in cent

intlFormatNumber(0.1, {
  minimumFractionDigits: 2,
  style: "percent",
});
// --> 0.10%
```

## Amount and Currency

Some currency have specificity (ex: allowing 3 decimals, or allowing 0 decimals).

Also, to avoid issues with float storages, amounts are stored on the API in the smalles unit possible (ex: cents for EUR, USD..., regular unit for the currency not accepting decimals).

To deal with this issue in app, several functions have been defined for you to use:

### Serializers

**SerializeAmount** - Use it to convert the amount value according to currency to be sent to the API

```ts
import { serializeAmount } from "~/core/serializers/serializeAmount";

serializeAmount(100, CurrencyEnum.Jpy); // --> 100 as JPY does not accepts decimals
serializeAmount(9.95, CurrencyEnum.Jpy); // --> 10 as JPY does not accepts decimals
serializeAmount(9.95, CurrencyEnum.Usd); // --> 995 as USD accepts 2 decimals
serializeAmount(100, CurrencyEnum.Bhd); // --> 100000 as BHD accepts 3 decimals
```

**DeserializeAmount** - Use it to convert an amount value received from the API to a readable unit according to the currency

```ts
import { deserializeAmount } from "~/core/serializers/serializeAmount";

deserializeAmount(100, CurrencyEnum.Jpy); // --> 100 as JPY does not accepts decimals and is stored in the JPY unit
deserializeAmount(9.95, CurrencyEnum.Jpy); // --> 10 as JPY does not accepts decimals
deserializeAmount(100, CurrencyEnum.Usd); // --> 1 as USD accepts 2 decimals and is stored in cents
deserializeAmount(0.1, CurrencyEnum.Bhd); // --> 100000 as BHD accepts 3 decimals
```

### Components

**Amount Input**
To be sure that accepted values match the currency constraints, we have a component `AmountInput` that will add the mandatory constraints to the input

```tsx
import { AmountInput, ComboBox } from "~/components/form";

const Form = () => {
  return (
    <AmountInput
      name="name"
      currency="USD"
      label={translate("text_624453d52e945301380e49b6")}
      value={valuePointer?.amount}
      onChange={handleUpdate}
      InputProps={{
        endAdornment: (
          <InputAdornment position="end">
            {getCurrencySymbol(currency)}
          </InputAdornment>
        ),
      }}
    />
  );
};
```

## Translations

### Use in the app

All the translations can be found in the [base.json file](https://github.com/getlago/lago-front/blob/main/translations/base.json). To use them you can use the **translate** function _(code [here](https://github.com/getlago/lago-front/blob/main/src/hooks/core/useInternationalization.ts#L41))_
_Note:_ The translations keys are generated through the `pnpm run translations:add {number}` command.

```ts
type translate = (
  key: string,
  data?: Record<string, string | number | undefined | null>,
  plural?: number
) => string;
```

### Translation with dynamic variable

Second argument of the **translate** function can be an array of data to use.
For each key, include `{{key}}` in your translation string - which will be parsed to replace with the given value.

```ts
// in the translation file
{
  "translation_key": "{{name}} has {{count}} cookies in her pocket."
}
```

```tsx
// in your component
<Typography>
  {translate("translation_key", {
    name: Morgane,
    count: 7,
  })}
</Typography>

// output --> "Morgane has 7 cookies in her pocket."
```

### Display links in a translation

```ts
{
  // In app link
  "translation_in_app_key_id": "Already have an account? <a data-text=\"Log in\" href=\"{{link}}\">-</a>",
  // Link to another website
  "translation_outer_key_id": "By signing up, you agree to our <a rel=\"external\" target=\"_blank\" href=\"https://www.getlago.com/terms-of-service\">Terms of Service</a> and <a rel=\"external\" target=\"_blank\" href=\"https://www.getlago.com/privacy-policy\">Privacy Policy</a>.\nAlready have an account? <a data-text=\"Log in\" href=\"{{link}}\">-</a>"
}
```

You will then be able to use this key as follow in your React component :

```tsx
import { useInternationalization } from '~/hooks/useInternationalization'

const MyComponent = () => {
    const { translate } = useInternationalization()

    return (
        <Typography html={translate('translation_key_id', { link: '/login' })} />
        <Typography html={translate('translation_outer_key_id')} />
    )
}
```

The output will then look like this :
<img height="80px" src="images/translations-with-link.png">

### Plurals

Third argument of the **translate** function can be a number :

- 0 means 'none'
- 1 means 'singular'
- 2 or more means plural

Then use `|` to split your translations string for the same key.

```ts
// in the translation file
{
  "translation_key": "I have no cake | I have {{ count }} cake | I have {{count}} cakes"
}
```

```tsx
// Let's say with have this component:
const MyComponent = ({ count }) => {
  return (
    <Typography>{translate("translation_key", { count }, count)}</Typography>
  );
};

// output for count === 0 --> "I have no cake"
// output for count === 1 --> "I have 1 cake"
// output for count === 4 --> "I have 4 cakes"
```

### Upload the translation keys (Lago team)

We are only using a command to handle our translations so you can easily add one key

1. Open your terminal in the front project
2. Execute the command `pnpm run translations:add`
3. you can even add multiple keys using `pnpm run translations:add {number}` like `pnpm run translations:add 3`

_Note_: If you want to update a translation, simply update the key in the base.json but also in the other translation files
