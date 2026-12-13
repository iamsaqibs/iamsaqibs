# Saqib Saeed

**Senior software engineer · Laravel, NestJS, TypeScript**

I build the parts of a product that have to get the answer right: the API behind a checkout, the order lookup behind an AI reply, and the fallback when the ERP stops answering.

[Portfolio](https://iamsaqibs.github.io/) · [LinkedIn](https://www.linkedin.com/in/iamsaqibs/) · [Email](mailto:msaqibsaeed4@gmail.com)

## Request to Resolution

```text
01  REQUEST     “Where is my order?”
02  CONTEXT     Retrieve the store’s support policy
03  TOOL CALL   Look up the order in the ERP
04  RESOLUTION  Return the status, or explain the timeout
```

**[Run the trace →](https://iamsaqibs.github.io/)** Try a successful lookup or an ERP timeout. The demo draws on a problem we tackled in Support Forge: unreliable connections to K3 and NetSuite. We built separate lookup tools for each ERP so the assistant could fetch live order data.

## Selected work

- **Support Forge · Production AI.** Built with NestJS and TypeScript, with tenant-specific retrieval, tool calls, streaming replies, and evaluations.
- **Locally.com · Commerce.** Built a Laravel and React checkout with Stripe, and worked on inventory ingestion and Elasticsearch indexing.
- **Victoria Plum · Developer tooling.** Built an internal Go tool to standardize local development environments.

## Open-source work

- **Laravel Framework:** [Preserve the original SQL Server error after rollback](https://github.com/laravel/framework/pull/62922) · [Handle concurrent facade stub creation on Windows](https://github.com/laravel/framework/pull/62920).
- **Qwen Code:** [Keep CLI output parseable in JSON mode](https://github.com/QwenLM/qwen-code/pull/17065).
- **Laradock:** [Enable Memcached in the PHP 7 workspace](https://github.com/laradock/laradock/pull/2932).
