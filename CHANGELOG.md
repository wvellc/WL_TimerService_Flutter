# Changelog

All notable changes to `timer_service_flutter` are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## 1.1.9 - 2026-03-03

### Fixed
- `onCompleted` no longer fires while a controller is being deleted. `stop()` with
  `deleteAfterStop: true` now marks the controller as disposing and skips the
  completion callback.
- The completion callback fires only once per run, and the tick worker is disposed
  safely before it runs.
- The completion callback runs in a microtask, so it still fires after the worker
  has been disposed.
- `isRunning` returns `false` while the controller is disposing.

### Changed
- Publishing target set to the private registry `https://registry.wveventures.com/pub`.
- The analyzer now excludes `build/**`.

## 1.1.8 - 2026-02-27

### Fixed
- `reset()` and natural completion no longer delete the controller. Both call
  `stop(deleteAfterStop: false)`, so the same controller can be restarted.

## 1.1.7 - 2026-02-27

### Added
- `stop()` accepts `deleteAfterStop` (default `true`). When `true`, the controller is
  removed from GetX after stopping to free resources.

### Changed
- A manual `stop()` call now deletes the controller by default. Pass
  `deleteAfterStop: false` to keep using the controller afterwards.

## 1.1.6 - 2026-02-26

### Fixed
- Each `TimerServiceController` keeps its own unique GetX tag. Before this, deletion
  used `hashCode` as the tag, which did not match the tag used at registration, so
  controllers were not removed.

## 1.1.5 - 2026-01-28

### Added
- `extendDuration(Duration)` adds time to the current run only. Extensions are kept
  by `resume()` and discarded by `start()`.

### Changed
- `start()` always begins from the original configured duration.

## 1.1.4 - 2026-01-28

### Added
- `reset(newDuration: ...)` restarts the timer with a new duration, which becomes the
  new baseline for later restarts.

## 1.1.3 - 2025-12-04

### Changed
- `stop()` and `pause()` freeze `remainingDuration` at the value it had when called,
  instead of jumping to zero.

## 1.1.2 - 2025-12-04

### Fixed
- Remaining time after `stop()` no longer resets to the original duration.

## 1.1.1 - 2025-12-04

### Added
- `TimerServiceController` replaces `FixedTimerController`. It is created with
  `TimerServiceController.init(duration:, stopAt:, precision:)` and needs no
  `Get.put()`.
- `start(onTick:, onCompleted:)`, `pause()`, `resume()`, `stop()` and `reset()`.
- `onTick` reports elapsed time in real seconds.
- `TimerService` is initialized automatically if it is not registered yet.
- `Duration` extensions: `remainingDays`, `remainingHours`, `remainingMinutes`,
  `remainingSeconds`.

### Removed
- `FixedTimerController` (`startTimer()` / `resetTimer()`).

## 1.1.0 - 2025-11-26

### Added
- `TimerPrecision` (`millisecond`, `second`, `minute`, `hour`) and
  `TimerService.init(precision:)` / `TimerService.setPrecision()`.
- Ticker-driven updates with drift correction and an immediate time sync when the
  app resumes.

## 1.0.1 - 2025-08-06

### Changed
- `TimerService` works in UTC.
- Reworked completion callbacks in `FixedTimerController`.

## 1.0.0 - 2025-07-31

### Added
- First release: `TimerService` (a GetX service exposing a reactive `currentTime`)
  and `FixedTimerController` for fixed-duration countdowns.
