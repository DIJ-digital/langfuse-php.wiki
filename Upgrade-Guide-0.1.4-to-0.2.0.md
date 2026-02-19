# Upgrade Guide: 0.1.4 to 0.2.0

## 1. Update the `Langfuse` constructor

Environment and label are now set at construction time instead of per-call.

```php
// Before
$langfuse = new Langfuse($transporter);
$langfuse->ingestion('production');

// After
$langfuse = new Langfuse($transporter, environment: 'production', label: 'latest');
$langfuse->ingestion();
```

## 2. Update `Ingestion::trace()` calls

`$name` is the first required parameter. `$traceId` is optional (auto-generated). Returns a `Trace` object.

```php
// Before
$langfuse->ingestion()->trace(
    input: $input,
    output: $output,
    traceId: 'my-trace-id',
    name: 'my-trace',
    sessionId: 'session-1',
    metadata: ['key' => 'value'],
);

// After
$trace = $langfuse->ingestion()->trace(
    name: 'my-trace',
    traceId: 'my-trace-id',   // optional, auto-generated if omitted
    sessionId: 'session-1',
    input: $input,
    output: $output,
    metadata: ['key' => 'value'],
);
```

## 3. Update `Ingestion::generation()` calls

Returns a `Generation` object. `$sessionId` has been removed (belongs on the trace).

```php
// Before
$langfuse->ingestion()->generation(
    input: $input,
    output: $output,
    traceId: 'my-trace-id',
    name: 'my-generation',
    sessionId: 'session-1',
    model: 'gpt-4',
);

// After
$generation = $langfuse->ingestion()->generation(
    traceId: 'my-trace-id',
    name: 'my-generation',
    input: $input,
    output: $output,
    model: 'gpt-4',
);

// Or use the fluent API
$trace = $langfuse->ingestion()->trace(name: 'my-trace');
$generation = $trace->generation(
    name: 'my-generation',
    input: $input,
    output: $output,
    model: 'gpt-4',
);
```

## 4. Update `Prompt::list()` usage

Returns a `Generator` with automatic pagination. The `$page` parameter is removed.

```php
// Before
$response = $langfuse->prompt()->list(name: 'my-prompt', page: 1);
foreach ($response->data as $item) {
    // ...
}

// After
foreach ($langfuse->prompt()->list(name: 'my-prompt') as $item) {
    // $item is a PromptListItem
}
```

## 5. Update `Prompt::text()` / `Prompt::chat()` version parameter

`$version` changed from `?string` to `?int`.

```php
// Before
$langfuse->prompt()->text('my-prompt', version: '1');

// After
$langfuse->prompt()->text('my-prompt', version: 1);
```

## 6. Implement new transporter methods (custom transporters only)

If you have a custom `TransporterInterface` implementation, add these two methods:

```php
public function delete(string $uri, array $options = []): ResponseInterface;
public function patchJson(string $uri, array $data = [], array $options = []): ResponseInterface;
```

No changes needed if you use the built-in `HttpTransporter`.
