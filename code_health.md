# Code Health

## 2026-12-26 - Look for Trouble

<!-- generated-by: llm-quality-scan -->

- repo: `lancer1977/retroachievements-layout-manager`
- path: `lancer1977/retroachievements-layout-manager`
- branch: `dev`
- trigger: scheduled
- reviewed_at_utc: 2026-12-26T08:43:44Z
- reviewed_from: `6aefec867a2e622a344322ef11e55effdc7b835a`
- validation_commands:
  - `shellcheck -f json1 -S warning`
  - `cs-static-patterns`
  - `dotnet build Retro Achievement Tracker.sln --nologo -v:q`
- next_review_at: 2027-01-09T00:00:00Z

### code issues

- active:
  - LQS-b1c8a953 | high | Async method returning void swallows unhandled exceptions | `Retro Achievement Tracker/Controllers/AchievementListController.cs:65` (`UpdateAchievementList`) | public async void UpdateAchievementList(List<Achievement> unlockedAchievements, List<Achievement> lockedAchievements, bool newGame)
  - LQS-579aafc8 | high | async void method swallows unhandled exceptions | `Retro Achievement Tracker/Controllers/AchievementListController.cs:192` (`AnimateAchievementList`) | public async void AnimateAchievementList()
  - LQS-e045d2b8 | high | Async method should not return void | `Retro Achievement Tracker/Controllers/AlertsController.cs:182` (`RunNotificationTask`) | private async void RunNotificationTask()
  - LQS-2dfb54cb | high | Async method should not return void | `Retro Achievement Tracker/Controllers/RecentUnlocksController.cs:123` (`PopulateRecentAchievementsWindow`) | public async void PopulateRecentAchievementsWindow()
  - LQS-aaa59698 | high | Async method should not return void | `Retro Achievement Tracker/Controllers/RelatedMediaController.cs:57` (`UpdateImage`) | public async void UpdateImage(bool forceUpdate)
  - LQS-ddafa1dd | high | Async method should not return void | `Retro Achievement Tracker/Controllers/StreamLabelController.cs:45` (`RunStreamLabelsTask`) | private async void RunStreamLabelsTask()
  - LQS-3f6f707c | high | async void method swallows unhandled exceptions | `Retro Achievement Tracker/Forms/FocusWindow.cs:124` (`SetFocus`) | public async void SetFocus(Achievement achievement)
  - LQS-a48ad414 | medium | Empty catch block swallows exceptions silently | `Retro Achievement Tracker/Models/UserSummaryConverter.cs:92` (`catch`) | catch (Exception) { }
- false_positives: none
- stale:
  - none
- reopened:
  - none
- status: active

### next

- recommended_next_slice: Fix `LQS-b1c8a953` (Async method returning void swallows unhandled exceptions) in `Retro Achievement Tracker/Controllers/AchievementListController.cs:65`
- owner: repository-owner
- follow_up_owner: repository-owner
- next_revisit_date: 2027-01-09
- next_work_picker_offered: housekeeping
- next_work_picker_choice: pending
