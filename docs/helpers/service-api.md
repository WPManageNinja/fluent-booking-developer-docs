---
title: Service API Index
description: Complete, source-parsed method index for the FluentBooking helper and service classes.
---

# Service API Index

Every public method on the helper and service classes integrators call directly, parsed from the plugin source. The [Helper Class Reference](/helpers/helper-class) groups the most useful ones with notes; this page is the complete list.

## Classes

| Class | Methods | Purpose |
| --- | --- | --- |
| [`Helper`](#helper) | 80 | Catch-all static service: meta access, URL builders, settings, encryption, sanitization, and lookups. |
| [`DateTimeHelper`](#datetimehelper) | 28 | Timezone-aware datetime conversion, formatting, and slot math. |
| [`LocationService`](#locationservice) | 6 | Meeting location types, their settings shape, and their rendered output. |
| [`PermissionManager`](#permissionmanager) | 22 | Capability checks for hosts, admins, and the REST policies. |
| [`BookingFieldService`](#bookingfieldservice) | 12 | Booking-form field definitions, validation, and stored answers. |
| [`EditorShortCodeParser`](#editorshortcodeparser) | 3 | Smartcode parsing used by email templates and landing pages. |

## Helper

`FluentBooking\App\Services\Helper` — `fluent-booking/app/Services/Helper.php`

| Method | Signature | Line |
| --- | --- | --- |
| `flushRuntimeCache` | `static flushRuntimeCache()` | 35 |
| `normalizeCalendarSlug` | `static normalizeCalendarSlug($slug)` | 650 |
| `resolveCalendarSlugChange` | `static resolveCalendarSlugChange($current, $submitted, $isAvailable)` | 670 |
| `suggestCalendarSlug` | `static suggestCalendarSlug($user)` | 693 |
| `getLandingUrlPrefix` | `static getLandingUrlPrefix()` | 726 |
| `isCalendarSlugAvailable` | `static isCalendarSlugAvailable($slug, $checkDb = true, $exceptId = false)` | 743 |
| `isEventSlugAvailable` | `static isEventSlugAvailable($slug, $checkDb = true, $calendarId = null, $exceptId = null)` | 775 |
| `getAppBaseUrl` | `static getAppBaseUrl($extension = '')` | 811 |
| `getAdminBookingUrl` | `static getAdminBookingUrl($bookingId)` | 816 |
| `getUpgradeUrl` | `static getUpgradeUrl($content = 'upgrade_page', $overrides = [])` | 836 |
| `getNextBookingGroup` | `static getNextBookingGroup()` | 859 |
| `getNextIndex` | `static getNextIndex()` | 870 |
| `getGlobalPaymentSettings` | `static getGlobalPaymentSettings()` | 879 |
| `isPaymentEnabled` | `static isPaymentEnabled($calendarEvent = null)` | 892 |
| `isPaymentConfigured` | `static isPaymentConfigured($method = 'stripe')` | 915 |
| `fluentbookingSanitizer` | `static fluentbookingSanitizer($input, $attribute = null, $fields = [])` | 929 |
| `getMeta` | `static getMeta($group, $objectId, $key, $withModel = false)` | 958 |
| `updateMeta` | `static updateMeta($group, $objectId, $key, $value)` | 976 |
| `deleteMeta` | `static deleteMeta($group, $objectId, $key)` | 994 |
| `getBookingMeta` | `static getBookingMeta($eventId, $metaKey, $withModel = false)` | 1002 |
| `updateBookingMeta` | `static updateBookingMeta($eventId, $metaKey, $value)` | 1015 |
| `getUserDisplayName` | `static getUserDisplayName($userId = null)` | 1032 |
| `getDisplayNameFromUser` | `static getDisplayNameFromUser($user)` | 1047 |
| `getUserEmail` | `static getUserEmail($userId = null)` | 1067 |
| `excerpt` | `static excerpt($text, $max_length = 160)` | 1080 |
| `generateSlotSlug` | `static generateSlotSlug($default, $calendar, $taken = [])` | 1114 |
| `getIp` | `static getIp($defalt = '127.0.0.1')` | 1131 |
| `resolveClientIp` | `static resolveClientIp($serverData)` | 1162 |
| `isValidPhoneNumber` | `static isValidPhoneNumber($phone)` | 1205 |
| `fcal_sanitize_html` | `static fcal_sanitize_html($html)` | 1319 |
| `fcal_backend_sanitizer` | `static fcal_backend_sanitizer($inputs, $sanitizeMap = [])` | 1384 |
| `fcalImplodeRecursive` | `static fcalImplodeRecursive($glue, array $array)` | 1414 |
| `sanitizeEventColor` | `static sanitizeEventColor($color, $default = '#0099ff')` | 1447 |
| `getEventColors` | `static getEventColors()` | 1474 |
| `getMeetingDurations` | `static getMeetingDurations()` | 1512 |
| `getMeetingMultiDurations` | `static getMeetingMultiDurations()` | 1538 |
| `getDurationLookup` | `static getDurationLookup($multiDuration = false)` | 1596 |
| `formatDuration` | `static formatDuration($totalMinutes)` | 1608 |
| `getBufferTimes` | `static getBufferTimes()` | 1633 |
| `getSlotIntervals` | `static getSlotIntervals()` | 1679 |
| `getBookingStatusChangingTimes` | `static getBookingStatusChangingTimes()` | 1733 |
| `getBookingPeriodOptions` | `static getBookingPeriodOptions()` | 1791 |
| `getWeekSelectTimes` | `static getWeekSelectTimes()` | 1802 |
| `getOverrideSelectTimes` | `static getOverrideSelectTimes()` | 1811 |
| `getWeeklyScheduleSchema` | `static getWeeklyScheduleSchema()` | 1820 |
| `getCustomFieldTypes` | `static getCustomFieldTypes()` | 1864 |
| `getDefaultTermsAndConditions` | `static getDefaultTermsAndConditions()` | 1926 |
| `getLatePaymentEmail` | `static getLatePaymentEmail($booking)` | 1940 |
| `getDefaultEmailNotificationSettings` | `static getDefaultEmailNotificationSettings()` | 1978 |
| `getAddToCalendarHtml` | `static getAddToCalendarHtml($assetUrl = '')` | 2130 |
| `getConfirmAndRejectButton` | `static getConfirmAndRejectButton($assetUrl = '')` | 2139 |
| `getIframeHtml` | `static getIframeHtml()` | 2148 |
| `getEditorShortCodes` | `static getEditorShortCodes($calendarEvent = null, $isHtmlSupported = false, $iframeHtml = '')` | 2155 |
| `encryptKey` | `static encryptKey($value)` | 2359 |
| `decryptKey` | `static decryptKey($raw_value)` | 2398 |
| `isValueEncrypted` | `static isValueEncrypted($value)` | 2450 |
| `debugLog` | `static debugLog($data)` | 2461 |
| `getGlobalSettings` | `static getGlobalSettings($settingsKey = null)` | 2490 |
| `getGlobalAdminSetting` | `static getGlobalAdminSetting($key = null, $default = null)` | 2565 |
| `getDefaultTimeFormat` | `static getDefaultTimeFormat()` | 2590 |
| `getDefaultBookingFilters` | `static getDefaultBookingFilters()` | 2604 |
| `getDefaultPaginations` | `static getDefaultPaginations()` | 2614 |
| `getVerifiedSenders` | `static getVerifiedSenders()` | 2624 |
| `getBookingReceiptLandingBaseUrl` | `static getBookingReceiptLandingBaseUrl()` | 2640 |
| `getGlobalModuleSettings` | `static getGlobalModuleSettings($cached = true)` | 2645 |
| `updateGlobalModuleSettings` | `static updateGlobalModuleSettings($settings = [])` | 2662 |
| `isModuleEnabled` | `static isModuleEnabled($module)` | 2673 |
| `fluentbooking_is_rtl` | `static fluentbooking_is_rtl()` | 2683 |
| `fluentBookingUserAvatar` | `static fluentBookingUserAvatar($id_or_email, $args)` | 2693 |
| `getPrefSettings` | `static getPrefSettings($cached = true)` | 2701 |
| `getPrefSettins` | `static getPrefSettins($cached = true)` | 2732 |
| `getFeatures` | `static getFeatures()` | 2737 |
| `getActiveThemeName` | `static getActiveThemeName()` | 2748 |
| `lockSlot` | `static lockSlot($event, $startTimeUtc, $endTimeUtc, $waitSeconds = 5)` | 2778 |
| `releaseSlotLocksAfterInsert` | `static releaseSlotLocksAfterInsert($locks)` | 2801 |
| `lockRoundRobinSlot` | `static lockRoundRobinSlot($event, $startTimeUtc, $endTimeUtc)` | 2839 |
| `clampPerPage` | `static clampPerPage($perPage, $maxPerPage = 100)` | 2851 |
| `checkRateLimit` | `static checkRateLimit($action, $limit, $window = 60, $perIp = true)` | 2872 |
| `dbTransaction` | `static dbTransaction($callback)` | 2904 |
| `safeUnserialize` | `static safeUnserialize($data)` | 2929 |

## DateTimeHelper

`FluentBooking\App\Services\DateTimeHelper` — `fluent-booking/app/Services/DateTimeHelper.php`

| Method | Signature | Line |
| --- | --- | --- |
| `getTimeZones` | `static getTimeZones($grouped = false)` | 7 |
| `getFlatGroupedTimeZones` | `static getFlatGroupedTimeZones()` | 30 |
| `getTimeZone` | `static getTimeZone()` | 56 |
| `zoneForManualOffset` | `static zoneForManualOffset($offset)` | 83 |
| `guessTimeZone` | `static guessTimeZone()` | 153 |
| `getValidatedTimeZone` | `static getValidatedTimeZone($requestedTimeZone)` | 164 |
| `isParsableDate` | `static isParsableDate($date)` | 186 |
| `convertToUtc` | `static convertToUtc($dateTime, $timezone, $format = 'Y-m-d H:i:s')` | 192 |
| `convertFromUtc` | `static convertFromUtc($dateTime, $timezone, $format = 'Y-m-d H:i:s')` | 201 |
| `convertToTimeZone` | `static convertToTimeZone($dateTime, $fromTimeZone, $toTimeZone, $format = 'Y-m-d H:i:s', $date = null)` | 213 |
| `isRealDate` | `static isRealDate($date)` | 238 |
| `getDateWithoutDST` | `static getDateWithoutDST($timezone)` | 247 |
| `convertToIso` | `static convertToIso($dateTime, $fromTimeZone = 'UTC')` | 255 |
| `convertFromIso` | `static convertFromIso($dateTime, $toTimeZone = 'UTC')` | 263 |
| `getIsoDurationInMinutes` | `static getIsoDurationInMinutes($duration)` | 271 |
| `getTimestamp` | `static getTimestamp($timezone = 'UTC')` | 282 |
| `formatToLocale` | `static formatToLocale($dateTime, $for = 'date')` | 291 |
| `getFormattedDate` | `static getFormattedDate($date, $from = '', $to = 'Y-m-d')` | 305 |
| `getAvailableDateFormats` | `static getAvailableDateFormats()` | 315 |
| `getFormattedEventTime` | `static getFormattedEventTime($eventTime)` | 340 |
| `convertPhpDateToDayJSFormay` | `static convertPhpDateToDayJSFormay($phpFormat)` | 353 |
| `getDateFormatter` | `static getDateFormatter($isDayJs = false)` | 433 |
| `getTimeFormatter` | `static getTimeFormatter($isDayJs = false)` | 443 |
| `getTodayDate` | `static getTodayDate($timezone = 'UTC', $format = 'Y-m-d')` | 453 |
| `getDayDifference` | `static getDayDifference($dateTime, $fromTimeZone, $toTimeZone, $refDate = 'now')` | 460 |
| `getDaylightSavingTime` | `static getDaylightSavingTime($timezone)` | 478 |
| `isDaylightSavingActive` | `static isDaylightSavingActive($dateTime, $timezone)` | 495 |
| `getI18nDateTimeConfig` | `static getI18nDateTimeConfig()` | 514 |

## LocationService

`FluentBooking\App\Services\LocationService` — `fluent-booking/app/Services/LocationService.php`

| Method | Signature | Line |
| --- | --- | --- |
| `getLocationIconHeadingHtml` | `static getLocationIconHeadingHtml($details = [], $calendarEvent = null)` | 11 |
| `getBookingLocationUrl` | `static getBookingLocationUrl(Booking $booking)` | 77 |
| `getLocationDetails` | `static getLocationDetails($calendarEvent, $userInput = [], $allInput = [])` | 92 |
| `getLocationsConfig` | `static getLocationsConfig()` | 184 |
| `getLocationOptions` | `static getLocationOptions($calendarEvent, $keyed = false)` | 189 |
| `sanitizePublicLocationSettings` | `static sanitizePublicLocationSettings($locationSettings)` | 230 |

## PermissionManager

`FluentBooking\App\Services\PermissionManager` — `fluent-booking/app/Services/PermissionManager.php`

| Method | Signature | Line |
| --- | --- | --- |
| `allPermissionSets` | `static allPermissionSets()` | 15 |
| `isSuperUser` | `static isSuperUser($context = null)` | 47 |
| `canManageCrmContacts` | `static canManageCrmContacts()` | 59 |
| `isCrmFeedKey` | `static isCrmFeedKey($key)` | 67 |
| `hasAllCalendarAccess` | `static hasAllCalendarAccess($readAccess = false)` | 72 |
| `canReadCalendar` | `static canReadCalendar($calendarId)` | 85 |
| `canUpdateCalendarEvent` | `static canUpdateCalendarEvent($slotId)` | 108 |
| `canBookOnEvent` | `static canBookOnEvent($calendarEvent)` | 130 |
| `canViewCalendarEvent` | `static canViewCalendarEvent($calendarEvent)` | 140 |
| `canWriteCalendar` | `static canWriteCalendar($calendarId)` | 145 |
| `canAssignHosts` | `static canAssignHosts($memberIds, $allowedIds)` | 173 |
| `assignableHostIds` | `static assignableHostIds()` | 203 |
| `hasCalendarAccess` | `static hasCalendarAccess($calendar)` | 210 |
| `currentUserHasAnyPermission` | `static currentUserHasAnyPermission()` | 217 |
| `userCan` | `static userCan($permissions)` | 226 |
| `canManageOtherHosts` | `static canManageOtherHosts()` | 258 |
| `getUserPermissions` | `static getUserPermissions($user = null, $formatted = false)` | 271 |
| `flushPermissionCache` | `static flushPermissionCache()` | 291 |
| `getMetaPermissions` | `static getMetaPermissions($userId = null)` | 417 |
| `getMenuPermission` | `static getMenuPermission()` | 439 |
| `userCanSeeAllBookings` | `static userCanSeeAllBookings()` | 475 |
| `userCanManageAllBookings` | `static userCanManageAllBookings()` | 485 |

## BookingFieldService

`FluentBooking\App\Services\BookingFieldService` — `fluent-booking/app/Services/BookingFieldService.php`

| Method | Signature | Line |
| --- | --- | --- |
| `getCustomFieldsData` | `static getCustomFieldsData($postedData, CalendarSlot $slot, $mappedKeys = null)` | 16 |
| `getBookingFields` | `static getBookingFields(CalendarSlot $calendarSlot, $cached = false)` | 86 |
| `getBookingFieldLabels` | `static getBookingFieldLabels(CalendarSlot $calendarSlot, $enabledOnly = false)` | 268 |
| `generateFieldName` | `static generateFieldName($calendarEvent, $fieldLabel)` | 284 |
| `maybeGenerateFieldName` | `static maybeGenerateFieldName($calendarEvent, $fieldValue)` | 303 |
| `getFormattedCustomBookingData` | `static getFormattedCustomBookingData(Booking $booking, $htmlSupport = true, $isPublic = false)` | 316 |
| `getCustomFields` | `static getCustomFields($calendarEvent, $withConfig = false)` | 360 |
| `getBookingFieldByName` | `static getBookingFieldByName($calendarEvent, $name)` | 384 |
| `hasPhoneNumberField` | `static hasPhoneNumberField($fields)` | 397 |
| `getUploadedFiles` | `static getUploadedFiles($fieldValue, $htmlSupport = true)` | 419 |
| `validateDateFields` | `static validateDateFields($customFieldsData, $calendarEvent)` | 440 |
| `sanitizeBookingFields` | `static sanitizeBookingFields($bookingFields, $calendarEvent = null)` | 470 |

## EditorShortCodeParser

`FluentBooking\App\Services\EditorShortCodeParser` — `fluent-booking/app/Services/EditorShortCodeParser.php`

| Method | Signature | Line |
| --- | --- | --- |
| `parse` | `static parse($parsable, $booking, $requireHtml = true)` | 25 |
| `parseHtml` | `static parseHtml($parsable, $booking, $requireHtml = true)` | 52 |
| `encodeUrlPathValue` | `static encodeUrlPathValue($value)` | 83 |
