## This page describes naming convention for email templates

Templates are stored as .ftl files in tenant config repository under `communication/emails` folder grouped by application that will use given template. During tenant config update TenantEmailTemplateService scans and stores template content in memory. 

Template path is configured by the following property: 
```yaml 
application:
  email-path-pattern: "\/config\/tenants\/(?<tenantName>[A-Z]*)\/communication\/emails\/(?<templateName>[a-zA-Z0-9-\/]*)\/(?<langKey>[a-z]*)\.ftl"
```
Conventions: 
1. All templates must be stored under some application folder. Example: if templates are used in some OTP api, they must be stored under `otp/` folder etc.
2. Templates can be grouped into nested folders under application folder, e.g. `otp/group-name/template-name`, `otp/group-name/sub-group-name/template-name`
3. Template file name must match language. Example: `otp/send-otp-on-email/en.ftl` is a English locale for send-otp-on-email template.

Example of compliant paths: 
```
otp/send-otp-on-email/en.ftl
otp/send-otp-on-email/ru.ftl
otp/send-otp-on-email/uk.ftl
activation/service-activation/notify-process-start/uk.ftl
activation/service-activation/notify-process-finish/en.ftl
```

Example of non-compliant paths: 
```
send-top-on-email.ftl
send-top-on-email/en.ftl
service-activation/notify-process-start/template.ftl
```