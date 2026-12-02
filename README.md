# Timer Service Flutter (using GetX)

A robust and efficient Flutter package for managing real-time, lifecycle-aware timers and countdowns using GetX. This package ensures accurate time updates, minimal UI re-rendering, and proper handling of app background/foreground transitions.

See [CHANGELOG.md](CHANGELOG.md) for release notes.

---

## Installation

The package is hosted on the private registry `https://registry.wveventures.com/pub`.

### 1. Authenticate (once per machine)

```bash
dart pub token add https://registry.wveventures.com/pub
```

Paste the registry token when prompted.

### 2. Add the dependency

```yaml
dependencies:
  flutter:
    sdk: flutter
  get: ^4.7.2
  timer_service_flutter:
    hosted: https://registry.wveventures.com/pub
    version: ^1.1.9
```

Then run:

```bash
flutter pub get
```

### 3. Import it

```dart
import 'package:timer_service_flutter/timer_service.dart';
```

This single import exposes `TimerService`, `TimerPrecision`, `TimerServiceController`
and the `Duration` extensions.

---

## 1. Initialize `TimerService`

Initialize the service once at app startup. You can optionally set the update
precision (default is `TimerPrecision.second`).

```dart
// main.dart
import 'package:flutter/material.dart';
import 'package:timer_service_flutter/timer_service.dart';

void main() {
  WidgetsFlutterBinding.ensureInitialized();
  TimerService.init(precision: TimerPrecision.second);
  runApp(const MyApp());
}
```

If you skip this step, `TimerServiceController.init()` initializes the service for you.

### `TimerPrecision` values

| Value                        | Updates `currentTime` when…                   |
|------------------------------|-----------------------------------------------|
| `TimerPrecision.millisecond` | the millisecond changes (highest CPU usage)   |
| `TimerPrecision.second`      | the second changes (default)                  |
| `TimerPrecision.minute`      | the minute changes                            |
| `TimerPrecision.hour`        | the hour changes                              |

Change it at runtime with `TimerService.setPrecision(TimerPrecision.minute)`.

### How it works

- Time comes from a Flutter `Ticker`, not `Timer.periodic()`.
- `currentTime` is a reactive UTC `DateTime` (`Rx<DateTime>`).
- If the device clock moves backwards, the service re-syncs immediately.
- When the app returns to the foreground, the time is synced right away.

---

## 2. Countdown to a future date/time

Observe `TimerService.currentTime` to show the time left until any `DateTime`.

```dart
import 'package:flutter/material.dart';
import 'package:get/get.dart';
import 'package:timer_service_flutter/timer_service.dart';

class FutureCountdownWidget extends StatelessWidget {
  FutureCountdownWidget({super.key, required this.targetDateTime});

  final DateTime targetDateTime; // compare in UTC
  final TimerService timerService = Get.find<TimerService>();

  @override
  Widget build(BuildContext context) {
    return Obx(() {
      final remaining = targetDateTime.toUtc().difference(timerService.currentTime.value);
      if (remaining.isNegative) return const Text('Event passed!');

      return Text(
        '${remaining.remainingDays}D '
        '${remaining.remainingHours}H '
        '${remaining.remainingMinutes}M '
        '${remaining.remainingSeconds}S',
      );
    });
  }
}
```

---

## 3. Fixed-duration countdown (e.g. OTP resend)

Create a `TimerServiceController` with `TimerServiceController.init()`. Each call
registers a new controller with its own unique GetX tag, so several timers can run
at once. No `Get.put()` is needed.

```dart
import 'package:flutter/material.dart';
import 'package:get/get.dart';
import 'package:timer_service_flutter/timer_service.dart';

class OtpController extends GetxController {
  final timer = TimerServiceController.init(duration: const Duration(seconds: 30));

  @override
  void onInit() {
    super.onInit();
    timer.start(
      onTick: (elapsed) => update(),
      onCompleted: (elapsed) => update(),
    );
  }

  void resend() {
    // Restart from the configured duration, keeping the same controller.
    timer.reset(onCompleted: (_) => update());
  }

  @override
  void onClose() {
    // Stop and remove the timer controller when this screen goes away.
    timer.stop(stopWithCompletion: false);
    super.onClose();
  }
}

class OtpResendWidget extends GetView<OtpController> {
  const OtpResendWidget({super.key});

  @override
  Widget build(BuildContext context) {
    return GetBuilder<OtpController>(
      builder: (c) {
        final remaining = c.timer.remainingDuration;
        return Column(
          children: [
            Text(c.timer.isFinished
                ? 'You can resend the OTP now'
                : 'Resend in ${remaining.remainingMinutes}:'
                    '${remaining.remainingSeconds.toString().padLeft(2, '0')}'),
            ElevatedButton(
              onPressed: c.timer.isFinished ? c.resend : null,
              child: const Text('Resend OTP'),
            ),
          ],
        );
      },
    );
  }
}
```

### `TimerServiceController` API

| Member | Description |
|--------|-------------|
| `TimerServiceController.init({required Duration duration, Duration stopAt = 1s, TimerPrecision precision = second})` | Creates and registers a controller. The countdown ends when the remaining time reaches `stopAt`. |
| `start({onTick, onCompleted})` | Starts from the configured duration. Any earlier `extendDuration()` is discarded. `onTick` receives the elapsed time in whole seconds. |
| `pause()` | Stops ticking and freezes `remainingDuration`. |
| `resume()` | Continues from the frozen remaining time. |
| `extendDuration(Duration extra)` | Adds time to the current run only. Kept by `resume()`, discarded by `start()`. |
| `reset({onCompleted, Duration? newDuration})` | Restarts the timer and keeps the controller. `newDuration` becomes the new configured duration. |
| `stop({bool stopWithCompletion = true, bool deleteAfterStop = true})` | Stops and freezes the remaining time. With `deleteAfterStop: true` (default) the controller is deleted from GetX and `onCompleted` is **not** called. Pass `deleteAfterStop: false` to keep the controller and fire `onCompleted`. |
| `remainingDuration` | Time left (`Duration.zero` once finished). |
| `isRunning` | `true` while counting down. |
| `isFinished` | `true` when the remaining time is zero. |

> **Note:** A manual `stop()` deletes the controller by default (since 1.1.7). Don't
> call `start()` on a controller after deleting it; create a new one with
> `TimerServiceController.init()`, or use `stop(deleteAfterStop: false)`.

When the countdown finishes on its own, the controller is **not** deleted, so you
can call `reset()` or `start()` on it again.

---

## `Duration` extensions

| Getter             | Returns                                  |
|--------------------|------------------------------------------|
| `remainingDays`    | full days (`inDays`)                     |
| `remainingHours`   | hours left after full days (0–23)        |
| `remainingMinutes` | minutes left after full hours (0–59)     |
| `remainingSeconds` | seconds left after full minutes (0–59)   |

---

## Publishing a new version (maintainers)

1. Bump `version` in `pubspec.yaml`.
2. Add an entry at the top of `CHANGELOG.md`.
3. Check the package:

   ```bash
   flutter pub publish --dry-run
   ```

4. Publish (`publish_to` in `pubspec.yaml` already points to the private registry):

   ```bash
   flutter pub publish
   ```
