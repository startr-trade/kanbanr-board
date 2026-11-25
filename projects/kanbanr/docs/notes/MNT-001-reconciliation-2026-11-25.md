# MNT-001 reconciliation, 25 Nov 2026

`kanbanr tests --json` at the code HEAD 87eebaf229f8 (sprint/SP-004, the v0.8.0 candidate tip), run after the release gate's `make ci` recorded 1448 results; the report took 1276 s. The raw output follows, unedited ([MNT-001](/p/kanbanr/feature/MNT-001) T6).

```json
{
  "head": "87eebaf229f8",
  "rows": [
    {
      "code": "FEAT-074",
      "requirement": "R-1",
      "test": "portfolio::tests::a_workspace_spans_the_boards_it_names",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-074",
      "requirement": "R-1",
      "test": "cli_workspace_spans_two_boards",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-074",
      "requirement": "R-2",
      "test": "portfolio::tests::a_workspace_spans_the_boards_it_names",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-074",
      "requirement": "R-3",
      "test": "doctor::tests::a_reference_outside_the_workspace_is_unverifiable_not_broken",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-074",
      "requirement": "R-4",
      "test": "tests::a_dependency_the_workspace_cannot_see_is_refused_by_default",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-074",
      "requirement": "R-5",
      "test": "cli_workspace_spans_two_boards",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-074",
      "requirement": "R-6",
      "test": "cli_workspace_spans_two_boards",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "DEF-121",
      "requirement": "R-1",
      "test": "review::tests::a_row_held_by_the_agent_is_not_listed_or_counted",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "DEF-121",
      "requirement": "R-2",
      "test": "review::tests::a_manual_check_not_yet_open_is_not_listed_or_counted",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "DEF-122",
      "requirement": "R-1",
      "test": "build::tests::the_task_tier_base_is_the_merge_base_with_the_line",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "DEF-122",
      "requirement": "R-2",
      "test": "build::tests::an_unprepared_check_is_not_run_rather_than_failed",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-067",
      "requirement": "R-1",
      "test": "steps::tests::a_step_is_appended_to_its_scopes_pending_file_and_flushed_to_disk",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-067",
      "requirement": "R-1",
      "test": "local_mode::step_records_a_pending_step_and_commits_nothing",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-067",
      "requirement": "R-2",
      "test": "steps::tests::a_step_text_is_one_line_of_at_most_200_characters",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-067",
      "requirement": "R-2",
      "test": "agentscope::tests::a_live_scope_may_record_steps_for_itself_only",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-067",
      "requirement": "R-2",
      "test": "local_mode::step_outside_a_scope_is_refused",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-067",
      "requirement": "R-3",
      "test": "now::tests::every_live_scope_is_listed_with_its_last_step",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-067",
      "requirement": "R-3",
      "test": "now::tests::a_scope_with_no_step_reads_from_its_claim",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-067",
      "requirement": "R-3",
      "test": "agentscope::tests::a_claim_records_the_agents_identity_when_known",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-067",
      "requirement": "R-4",
      "test": "now::tests::a_quiet_scope_past_the_threshold_reads_as_stalled",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-067",
      "requirement": "R-4",
      "test": "now::tests::a_scope_holding_or_waiting_for_a_build_slot_is_building_not_stalled",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-067",
      "requirement": "R-4",
      "test": "web::check_now_agent_turns_stalled_on_the_clock",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-067",
      "requirement": "R-5",
      "test": "steps::tests::recent_reads_only_the_days_since_the_oldest_live_claim_and_the_pending_files",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-067",
      "requirement": "R-6",
      "test": "buildrun::tests::a_scoped_build_records_its_wait_and_result_as_steps",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-067",
      "requirement": "R-7",
      "test": "watcher::tests::a_changed_path_maps_to_its_slice_tags",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-067",
      "requirement": "R-7",
      "test": "watcher::tests::a_pending_step_bumps_only_the_live_generation",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-067",
      "requirement": "R-7",
      "test": "view_daemon::a_step_reaches_the_now_route_within_one_watcher_pass",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-067",
      "requirement": "R-8",
      "test": "local_mode::now_prints_each_live_agent_and_its_last_step",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-067",
      "requirement": "R-8",
      "test": "view_daemon::now_json_matches_the_daemon_route",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-067",
      "requirement": "R-9",
      "test": "recover::tests::the_brief_names_stalled_agents",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-067",
      "requirement": "R-10",
      "test": "web::check_now_agents_panel_rows",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-067",
      "requirement": "R-10",
      "test": "web::check_now_agents_offer_no_action",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-067",
      "requirement": "R-11",
      "test": "web::check_now_reads_an_older_daemon",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-067",
      "requirement": "R-12",
      "test": "now::tests::agents_are_computed_within_budget",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-067",
      "requirement": "R-12",
      "test": "steps::tests::a_flush_of_a_tasks_steps_meets_its_budget",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-067",
      "requirement": "R-13",
      "test": "steps::tests::a_flush_moves_pending_steps_into_their_day_files_once",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-067",
      "requirement": "R-13",
      "test": "steps::tests::a_flush_that_dies_before_its_commit_loses_no_step",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-067",
      "requirement": "R-13",
      "test": "steps::tests::a_flush_repeated_after_its_commit_records_nothing_twice",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-067",
      "requirement": "R-13",
      "test": "local_mode::completing_the_task_commits_its_steps_in_the_same_commit",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-067",
      "requirement": "R-13",
      "test": "local_mode::an_expired_scopes_pending_steps_are_committed_by_the_next_write",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-067",
      "requirement": "R-14",
      "test": "steps::tests::a_pending_step_file_is_not_a_board_change",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-067",
      "requirement": "R-14",
      "test": "writejournal::tests::recovery_leaves_pending_steps_alone",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-067",
      "requirement": "R-14",
      "test": "write::tests::a_pending_step_file_never_refuses_a_scoped_write",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-067",
      "requirement": "R-15",
      "test": "doctor::tests::a_dead_scopes_pending_steps_are_named_and_fixed",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-067",
      "requirement": "R-15",
      "test": "local_mode::check_names_pending_steps_left_by_a_dead_scope",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-067",
      "requirement": "R-16",
      "test": "web::check_now_agents_summary_names_moving_building_and_stalled",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-068",
      "requirement": "R-1",
      "test": "now::tests::status_counts_match_the_flow_plan_and_task_log",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-068",
      "requirement": "R-1",
      "test": "now::tests::the_status_scope_is_the_sprint_else_the_release_else_the_open_board",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-068",
      "requirement": "R-2",
      "test": "now::tests::left_is_zero_exactly_when_every_agent_task_is_completed",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-068",
      "requirement": "R-3",
      "test": "now::tests::status_names_the_critical_path_its_length_and_next_task",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-068",
      "requirement": "R-4",
      "test": "now::tests::what_blocks_parallelism_is_grouped_by_reason",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-068",
      "requirement": "R-5",
      "test": "now::tests::items_not_started_and_untasked_are_named",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-068",
      "requirement": "R-6",
      "test": "now::tests::what_waits_on_the_person_joins_attention_and_gated_tasks",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-068",
      "requirement": "R-7",
      "test": "now::tests::the_bound_is_the_first_that_binds_in_principle_order",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-068",
      "requirement": "R-7",
      "test": "now::tests::each_bound_names_its_number_and_link",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-068",
      "requirement": "R-8",
      "test": "now::tests::the_now_answer_holds_no_date_a_person_did_not_set",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-068",
      "requirement": "R-8",
      "test": "web::check_now_shows_no_unset_date",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-068",
      "requirement": "R-9",
      "test": "web::check_now_bound_leads_the_surface",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-068",
      "requirement": "R-9",
      "test": "web::check_now_every_number_is_a_link",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-068",
      "requirement": "R-10",
      "test": "local_mode::status_prints_the_sprint_in_agent_hours",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-068",
      "requirement": "R-11",
      "test": "recover::tests::the_brief_leads_with_the_bound",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-068",
      "requirement": "R-12",
      "test": "now::tests::an_unreadable_part_is_named_and_its_bound_left_out",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-068",
      "requirement": "R-13",
      "test": "view_daemon::the_now_read_meets_its_budget",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-068",
      "requirement": "R-13",
      "test": "monitor_reads::the_now_read_stays_within_its_byte_budget",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-068",
      "requirement": "R-14",
      "test": "web::check_now_is_keyboard_and_screen_reader_friendly",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-068",
      "requirement": "R-14",
      "test": "web::check_ui_uses_tokens_only",
      "state": "planned",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-068",
      "requirement": "R-14",
      "test": "web::check_contrast_pairs",
      "state": "planned",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-068",
      "requirement": "R-16",
      "test": "budget::tests::the_budget_counts_decisions_failing_guards_and_ending_delegations",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-068",
      "requirement": "R-16",
      "test": "budget::tests::delegated_verdicts_and_health_alerts_never_count",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-068",
      "requirement": "R-17",
      "test": "budget::tests::the_cap_is_set_else_calibrated_from_sittings_else_15",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-068",
      "requirement": "R-17",
      "test": "budget::tests::a_sitting_ends_after_45_minutes_without_a_verdict",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-068",
      "requirement": "R-18",
      "test": "write::tests::an_agents_write_that_adds_a_decision_is_refused_over_the_cap",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-068",
      "requirement": "R-18",
      "test": "write::tests::the_persons_writes_and_verdicts_are_never_held_by_the_budget",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-068",
      "requirement": "R-18",
      "test": "local_mode::over_the_cap_a_definition_put_up_for_approval_is_refused_naming_the_cap",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-068",
      "requirement": "R-19",
      "test": "recover::tests::the_brief_says_when_the_budget_is_full",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-068",
      "requirement": "R-19",
      "test": "local_mode::ready_over_the_cap_lists_verdict_free_work_first",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-068",
      "requirement": "R-20",
      "test": "web::check_now_budget_meter_shows_open_against_the_cap",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-068",
      "requirement": "R-20",
      "test": "web::check_now_page_mounts_bound_budget_status_and_summaries",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-069",
      "requirement": "R-1",
      "test": "clarifications::tests::a_decision_is_appended_with_who_role_task_commits_and_design_rev",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-069",
      "requirement": "R-1",
      "test": "clarifications::tests::entries_are_never_rewritten_and_ids_never_reused",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-069",
      "requirement": "R-1",
      "test": "local_mode::decide_records_a_clarification_on_the_item",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-069",
      "requirement": "R-2",
      "test": "clarifications::tests::an_answer_or_an_acceptance_joins_its_question",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-069",
      "requirement": "R-2",
      "test": "agentscope::tests::a_build_scope_may_ask_on_its_own_item_only",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-069",
      "requirement": "R-3",
      "test": "local_mode::a_build_agent_asks_but_cannot_decide_or_fold",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-069",
      "requirement": "R-4",
      "test": "clarifications::tests::fold_needs_a_design_change_since_the_decision",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-069",
      "requirement": "R-4",
      "test": "clarifications::tests::no_design_change_needs_a_reason",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-069",
      "requirement": "R-4",
      "test": "clarifications::tests::an_open_question_cannot_be_folded",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-069",
      "requirement": "R-5",
      "test": "clarifications::tests::the_docs_folded_signoff_is_held_while_one_is_unfolded",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-069",
      "requirement": "R-5",
      "test": "readiness::tests::clarifications_folded_is_judged_where_docs_updated_is_asked",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-069",
      "requirement": "R-6",
      "test": "local_mode::why_names_the_clarifications_of_the_commit_and_its_task",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-069",
      "requirement": "R-7",
      "test": "local_mode::recover_names_open_build_questions",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-069",
      "requirement": "R-8",
      "test": "dispatch::tests::the_clarifications_route_filters_by_item_and_state",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-069",
      "requirement": "R-8",
      "test": "batch::tests::clarification_ops_apply_in_one_call_under_the_same_rules",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-069",
      "requirement": "R-9",
      "test": "web::check_clarifications_list_says_state_who_and_why",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-069",
      "requirement": "R-9",
      "test": "web::check_clarifications_are_read_through_the_cache_by_tag",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-069",
      "requirement": "R-9",
      "test": "watcher::tests::clarification_files_carry_the_clarifications_tag",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-069",
      "requirement": "R-10",
      "test": "clarifications::tests::a_referred_question_waits_on_the_person",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-069",
      "requirement": "R-10",
      "test": "attention::tests::questions_waiting_on_the_person_count_and_others_do_not",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-069",
      "requirement": "R-10",
      "test": "web::check_inbox_agent_questions_group_shows_only_while_one_waits",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-069",
      "requirement": "R-11",
      "test": "review_groups::the_person_accepts_an_agents_reading_from_the_inbox",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-069",
      "requirement": "R-11",
      "test": "clarifications::tests::a_question_referred_to_the_person_is_not_the_coordinators_to_decide",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-069",
      "requirement": "R-12",
      "test": "monitor_reads::the_clarification_reads_stay_within_their_budget",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-070",
      "requirement": "R-1",
      "test": "handbacks::tests::a_handback_gathers_the_scopes_commits_board_writes_tests_tasks_and_questions",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-070",
      "requirement": "R-1",
      "test": "local_mode::a_build_agent_hands_back_from_its_worktree",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-070",
      "requirement": "R-1",
      "test": "handbacks::tests::a_handback_commits_the_scopes_pending_steps_with_it",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-070",
      "requirement": "R-2",
      "test": "handbacks::tests::files_outside_the_tasks_footprints_are_named",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-070",
      "requirement": "R-3",
      "test": "handbacks::tests::red_first_evidence_comes_from_steps_builds_or_the_agents_word",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-070",
      "requirement": "R-4",
      "test": "handbacks::tests::the_agents_words_and_proposals_are_kept_as_given",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-070",
      "requirement": "R-5",
      "test": "handbacks::tests::a_refused_test_record_becomes_a_proposal_to_add_the_test",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-070",
      "requirement": "R-5",
      "test": "handbacks::tests::a_refused_doc_write_becomes_a_doc_proposal_with_its_content",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-070",
      "requirement": "R-6",
      "test": "local_mode::a_handback_outside_a_scope_is_refused",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-070",
      "requirement": "R-6",
      "test": "handbacks::tests::a_handback_is_written_once_and_never_rewritten",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-070",
      "requirement": "R-7",
      "test": "handbacks::tests::applying_a_doc_proposal_writes_the_doc_and_closes_it",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-070",
      "requirement": "R-7",
      "test": "handbacks::tests::applying_a_test_proposal_adds_the_test_and_records_its_result",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-070",
      "requirement": "R-7",
      "test": "handbacks::tests::a_doc_changed_since_the_proposal_is_not_overwritten",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-070",
      "requirement": "R-7",
      "test": "handbacks::tests::a_proposal_not_accepted_is_not_applied_by_an_agent",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-070",
      "requirement": "R-7",
      "test": "review_groups::the_person_accepts_a_proposal_from_the_inbox",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-070",
      "requirement": "R-8",
      "test": "local_mode::a_build_agent_cannot_apply_a_proposal",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-070",
      "requirement": "R-9",
      "test": "dispatch::tests::the_handback_routes_list_summaries_and_serve_one",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-070",
      "requirement": "R-9",
      "test": "attention::tests::open_proposals_are_counted_decisions_of_the_person",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-070",
      "requirement": "R-10",
      "test": "web::check_handback_card_links_and_says_what_is_missing",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-070",
      "requirement": "R-10",
      "test": "web::check_handbacks_are_read_through_the_cache_by_tag",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-070",
      "requirement": "R-10",
      "test": "watcher::tests::handback_files_carry_the_handbacks_and_item_tags",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-070",
      "requirement": "R-11",
      "test": "handbacks::tests::gathering_a_long_lane_stays_within_budget",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-070",
      "requirement": "R-11",
      "test": "monitor_reads::the_handback_list_stays_within_its_budget",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-071",
      "requirement": "R-1",
      "test": "buildplan::tests::a_check_names_its_gate_key_from_its_crates_or_script",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-071",
      "requirement": "R-1",
      "test": "buildrun::tests::a_run_records_the_worktrees_commit_and_whether_it_was_dirty",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-071",
      "requirement": "R-2",
      "test": "line::tests::a_red_gate_stays_red_until_a_newer_commit_is_green",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-071",
      "requirement": "R-2",
      "test": "line::tests::a_run_at_an_older_commit_or_a_dirty_tree_does_not_count",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-071",
      "requirement": "R-3",
      "test": "line::tests::a_docs_or_test_only_change_keeps_the_green_valid",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-071",
      "requirement": "R-3",
      "test": "line::tests::a_shipped_code_change_marks_the_green_stale",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-071",
      "requirement": "R-3",
      "test": "config::tests::gate_test_patterns_default_and_validate",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-071",
      "requirement": "R-4",
      "test": "line::tests::recorded_gate_results_join_the_line_gates",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-071",
      "requirement": "R-5",
      "test": "line::tests::merges_name_their_item_branch_queue_entry_and_fast_path",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-071",
      "requirement": "R-5",
      "test": "line::tests::a_merge_that_resolved_a_conflict_names_its_files",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-071",
      "requirement": "R-6",
      "test": "line::tests::open_conflicts_come_from_the_queue_and_a_line_worktree_mid_merge",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-071",
      "requirement": "R-7",
      "test": "line::tests::a_break_names_the_merges_between_green_and_red",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-071",
      "requirement": "R-8",
      "test": "local_mode::build_line_json_matches_the_route",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-071",
      "requirement": "R-8",
      "test": "dispatch::tests::the_line_route_says_what_it_could_not_read",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-071",
      "requirement": "R-8",
      "test": "memo::tests::the_line_is_never_memoised",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-071",
      "requirement": "R-9",
      "test": "line::tests::a_red_gate_leads_the_headline_with_its_suspects",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-071",
      "requirement": "R-9",
      "test": "attention::tests::a_red_line_gate_never_reaches_attention",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-071",
      "requirement": "R-9",
      "test": "web::check_line_indicator_is_an_interrupt_while_a_gate_is_red",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-071",
      "requirement": "R-10",
      "test": "web::check_line_panel_says_each_gates_state_in_words",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-071",
      "requirement": "R-10",
      "test": "web::check_line_is_read_through_the_cache_by_tag",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-071",
      "requirement": "R-11",
      "test": "line::tests::the_line_state_loads_within_budget",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-072",
      "requirement": "R-1",
      "test": "machine::tests::a_slot_held_by_a_process_that_is_not_a_build_is_found",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-072",
      "requirement": "R-1",
      "test": "machine::tests::the_probe_takes_no_slot_lock_and_removes_nothing",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-072",
      "requirement": "R-2",
      "test": "health::tests::a_slot_held_with_nothing_building_raises_its_alert",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-072",
      "requirement": "R-2",
      "test": "local_mode::build_status_flags_a_slot_held_with_nothing_building",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-072",
      "requirement": "R-3",
      "test": "health::tests::memory_disk_and_load_past_their_limits_raise_alerts",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-072",
      "requirement": "R-4",
      "test": "health::tests::a_stalled_agent_raises_an_alert_naming_its_scope",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-072",
      "requirement": "R-5",
      "test": "health::tests::a_board_dirty_for_longer_than_a_minute_raises_an_alert",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-072",
      "requirement": "R-5",
      "test": "health::tests::a_pending_step_file_never_raises_board_dirty",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-072",
      "requirement": "R-6",
      "test": "health::tests::clearing_the_condition_clears_the_alert",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-072",
      "requirement": "R-7",
      "test": "health::tests::a_normal_build_raises_no_alert",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-072",
      "requirement": "R-8",
      "test": "health::tests::every_alert_names_its_cause_and_a_safe_action",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-072",
      "requirement": "R-9",
      "test": "attention::tests::open_alerts_never_reach_attention",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-072",
      "requirement": "R-9",
      "test": "recover::tests::the_brief_leads_with_open_alerts",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-072",
      "requirement": "R-9",
      "test": "web::check_run_indicator_follows_open_alerts",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-072",
      "requirement": "R-10",
      "test": "background::tests::an_alert_opening_or_clearing_sends_the_machine_slice",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-072",
      "requirement": "R-10",
      "test": "memo::tests::a_machine_change_restamps_only_the_reads_that_look_at_it",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-072",
      "requirement": "R-11",
      "test": "local_mode::now_follow_prints_an_alert_when_it_opens_and_when_it_clears",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-072",
      "requirement": "R-12",
      "test": "web::check_now_alert_cards_and_quiet_when_well",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-072",
      "requirement": "R-12",
      "test": "web::check_now_alerts_summary_is_one_line_and_quiet_when_well",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-072",
      "requirement": "R-13",
      "test": "health::tests::alerts_show_no_absolute_path_or_full_command",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-072",
      "requirement": "R-14",
      "test": "machine::tests::the_probe_and_alerts_meet_their_budget",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-073",
      "requirement": "R-1",
      "test": "guards::tests::every_guard_names_at_least_one_test_that_exists",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-073",
      "requirement": "R-1",
      "test": "guards::tests::every_refusal_wording_is_one_the_code_uses",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-073",
      "requirement": "R-1",
      "test": "guards::tests::a_result_for_a_test_its_requirement_does_not_name_is_refused",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-073",
      "requirement": "R-2",
      "test": "guards::tests::a_guards_test_result_comes_from_its_tracked_record_and_newest_run",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-073",
      "requirement": "R-2",
      "test": "guards::tests::a_guard_whose_test_no_item_tracks_reads_unproven",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-073",
      "requirement": "R-3",
      "test": "guards::tests::a_refusal_row_is_appended_with_its_guard_caller_and_scope",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-073",
      "requirement": "R-3",
      "test": "guards::tests::a_refused_command_is_cut_and_its_secrets_redacted",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-073",
      "requirement": "R-3",
      "test": "local_mode::a_refused_queue_run_appears_under_its_guard",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-073",
      "requirement": "R-4",
      "test": "tests::the_guard_denies_even_when_the_refusal_log_cannot_be_written",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-073",
      "requirement": "R-5",
      "test": "hookhealth::tests::each_finding_names_its_hook_point",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-073",
      "requirement": "R-5",
      "test": "guards::tests::hook_health_comes_from_the_newest_snapshot_with_its_age",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-073",
      "requirement": "R-6",
      "test": "local_mode::guards_json_matches_the_route",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-073",
      "requirement": "R-6",
      "test": "dispatch::tests::the_guards_route_serves_the_catalogue_with_the_last_refusal",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-073",
      "requirement": "R-7",
      "test": "attention::tests::a_red_guard_is_one_counted_decision_of_the_person",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-073",
      "requirement": "R-7",
      "test": "web::check_failing_guard_band_names_the_guard_and_its_test",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-073",
      "requirement": "R-8",
      "test": "web::check_guards_panel_says_each_guards_state_and_evidence",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-073",
      "requirement": "R-8",
      "test": "web::check_guards_are_read_through_the_cache_by_tag",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-073",
      "requirement": "R-9",
      "test": "web::check_autonomy_line_names_delegations_verdicts_items_and_what_was_done",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-073",
      "requirement": "R-9",
      "test": "web::check_autonomy_line_warns_while_a_delegation_ends_soon",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-073",
      "requirement": "R-10",
      "test": "guards::tests::refusals_are_recorded_and_read_within_budget",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-077",
      "requirement": "R-1",
      "test": "index::tests::deleting_the_index_changes_no_answer",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-077",
      "requirement": "R-2",
      "test": "index::tests::a_new_commit_is_indexed_incrementally",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-077",
      "requirement": "R-3",
      "test": "index::tests::a_reset_or_rebase_rebuilds",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-077",
      "requirement": "R-3",
      "test": "index::tests::a_corrupt_index_is_rebuilt_and_the_read_still_answers",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-077",
      "requirement": "R-4",
      "test": "index::tests::killed_mid_update_recovers",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-077",
      "requirement": "R-5",
      "test": "index::tests::index_answers_equal_file_answers_over_random_histories",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-077",
      "requirement": "R-6",
      "test": "index::tests::readers_never_wait_on_the_writer",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-077",
      "requirement": "R-7",
      "test": "index::perf::page_reads_flat_across_history_length",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-077",
      "requirement": "R-8",
      "test": "index::perf::full_build_on_this_board",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-077",
      "requirement": "R-9",
      "test": "ci::the_release_binary_links_no_database_library",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-077",
      "requirement": "R-10",
      "test": "index::tests::every_read_route_declares_its_inputs",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-077",
      "requirement": "R-10",
      "test": "index::tests::a_change_to_a_slice_refreshes_every_answer_that_reads_it",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-077",
      "requirement": "R-11",
      "test": "index::tests::an_undeclared_read_route_fails_naming_it",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-080",
      "requirement": "R-1",
      "test": "reviewgroups::tests::no_item_is_in_two_rows_of_a_group",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-080",
      "requirement": "R-1",
      "test": "reviewgroups::tests::a_delegated_row_carries_each_verdict_as_a_part",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-080",
      "requirement": "R-1",
      "test": "reviewgroups::tests::a_decision_on_a_merged_row_sends_each_part",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-080",
      "requirement": "R-1",
      "test": "web::check_inbox_manual_row_does_not_repeat_its_item",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-080",
      "requirement": "R-2",
      "test": "reviewgroups::tests::delegated_verdicts_are_a_digest_and_never_counted",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-080",
      "requirement": "R-2",
      "test": "attention::tests::delegated_verdicts_never_count_in_needs_you",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-080",
      "requirement": "R-2",
      "test": "web::check_inbox_digest_counts_since_the_last_look",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-080",
      "requirement": "R-2",
      "test": "web::check_inbox_digest_marks_are_quiet_and_keep_all_takes_the_shown_rows",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-080",
      "requirement": "R-2",
      "test": "web::check_inbox_digest_is_one_card_per_delegation_with_a_spot_check",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-080",
      "requirement": "R-3",
      "test": "web::check_inbox_warns_of_a_delegation_ending",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-080",
      "requirement": "R-3",
      "test": "reviewgroups::tests::ratify_stays_a_counted_decision_group",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-080",
      "requirement": "R-3",
      "test": "web::check_inbox_names_a_failing_guard_above_the_groups",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-080",
      "requirement": "R-4",
      "test": "web::check_inbox_manual_row_offers_passed_and_failed",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-080",
      "requirement": "R-4",
      "test": "web::check_inbox_row_verdict_asks_first_with_the_check",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-080",
      "requirement": "R-4",
      "test": "web::check_inbox_row_shows_its_primary_verb_and_folds_the_rest",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-080",
      "requirement": "R-5",
      "test": "reviewgroups::tests::every_pill_has_its_facet",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-080",
      "requirement": "R-5",
      "test": "web::check_inbox_pill_filter_is_or_within_a_facet_and_across_facets_and",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-080",
      "requirement": "R-5",
      "test": "web::check_inbox_pill_filter_lives_in_the_url",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-080",
      "requirement": "R-5",
      "test": "web::check_inbox_select_all_takes_the_filtered_rows",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-080",
      "requirement": "R-6",
      "test": "reviewgroups::tests::every_approve_row_has_one_state_pill",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-080",
      "requirement": "R-6",
      "test": "web::check_inbox_approve_subheadings_follow_the_state_order",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-080",
      "requirement": "R-7",
      "test": "web::check_inbox_selection_bar_count_equals_what_is_sent",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-080",
      "requirement": "R-7",
      "test": "web::check_inbox_hidden_selected_rows_are_counted_apart_and_never_sent",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-080",
      "requirement": "R-7",
      "test": "web::check_review_prepared_rows_arrive_unselected",
      "state": "planned",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-080",
      "requirement": "R-8",
      "test": "web::check_inbox_dialog_lists_every_row_it_sends",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-080",
      "requirement": "R-8",
      "test": "web::check_inbox_dialog_holds_focus_and_escape_cancels",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-080",
      "requirement": "R-9",
      "test": "reviewgroups::tests::withdraw_maps_each_action_to_its_withdrawal",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-080",
      "requirement": "R-9",
      "test": "write::tests::an_undo_withdraws_each_verdict_in_one_commit",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-080",
      "requirement": "R-9",
      "test": "review_groups::twelve_confirmed_checks_and_one_undone_from_the_monitor",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-080",
      "requirement": "R-9",
      "test": "web::check_inbox_toast_offers_undo_for_ten_seconds",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-080",
      "requirement": "R-9",
      "test": "web::check_inbox_just_decided_rows_undo_one",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-080",
      "requirement": "R-10",
      "test": "origin::tests::withdrawing_a_manual_result_is_the_persons_own",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-080",
      "requirement": "R-11",
      "test": "reviewgroups::tests::a_group_counts_its_rows_of_the_release_being_cut",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-080",
      "requirement": "R-11",
      "test": "web::check_inbox_opens_on_the_release_being_cut",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-080",
      "requirement": "R-11",
      "test": "web::check_inbox_unknown_group_says_so",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-080",
      "requirement": "R-11",
      "test": "web::check_inbox_remembers_the_last_group",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-080",
      "requirement": "R-12",
      "test": "reviewgroups::tests::every_group_and_signoff_has_a_title_from_the_glossary",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-080",
      "requirement": "R-12",
      "test": "review_groups::groups_are_titled_alike_on_two_processes",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-080",
      "requirement": "R-12",
      "test": "web::check_inbox_tab_shows_title_and_term",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-080",
      "requirement": "R-13",
      "test": "web::check_inbox_help_shows_once_until_dismissed",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-080",
      "requirement": "R-13",
      "test": "web::check_inbox_rows_do_not_repeat_sentences",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-080",
      "requirement": "R-14",
      "test": "web::check_inbox_keys_move_select_and_ask",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-080",
      "requirement": "R-15",
      "test": "web::check_inbox_retired_toggle_lists_retired_checks",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-080",
      "requirement": "R-15",
      "test": "web::check_inbox_reopen_withdraws_a_retirement",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-080",
      "requirement": "R-16",
      "test": "web::check_inbox_rows_stack_at_390",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-080",
      "requirement": "R-17",
      "test": "review_groups::the_summary_and_a_group_slice_meet_their_budgets",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-080",
      "requirement": "R-17",
      "test": "review_groups::the_inbox_slices_stay_within_their_byte_budget",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-080",
      "requirement": "R-17",
      "test": "web::check_inbox_renders_200_rows_within_budget",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-080",
      "requirement": "R-18",
      "test": "web::check_inbox_is_keyboard_and_screen_reader_friendly",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-080",
      "requirement": "R-18",
      "test": "web::check_ui_uses_tokens_only",
      "state": "planned",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-080",
      "requirement": "R-18",
      "test": "web::check_contrast_pairs",
      "state": "planned",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-080",
      "requirement": "R-19",
      "test": "readiness::tests::no_gate_waits_on_a_keep_of_delegated_verdicts",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-080",
      "requirement": "R-19",
      "test": "web::check_inbox_digest_never_ages_into_a_warning",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-080",
      "requirement": "R-20",
      "test": "web::check_inbox_badge_counts_decisions_only_and_shows_the_digest_apart",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-081",
      "requirement": "R-2",
      "test": "monitor_reads::an_items_manual_standing_is_read_alone",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-081",
      "requirement": "R-3",
      "test": "web::check_item_page_shows_a_retired_check_apart",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-081",
      "requirement": "R-3",
      "test": "web::check_item_page_names_who_judged_a_manual_check",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-081",
      "requirement": "R-4",
      "test": "export::tests::a_retired_check_says_so_in_the_brief",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-081",
      "requirement": "R-4",
      "test": "export::tests::a_brief_without_retired_checks_is_unchanged",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-081",
      "requirement": "R-5",
      "test": "monitor_reads::retired_checks_are_listed_with_their_reason",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-081",
      "requirement": "R-6",
      "test": "view_daemon::manual_standings_meet_their_budget",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-087",
      "requirement": "R-1",
      "test": "where_json_asks_for_code_prefixes_with_family_map",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-087",
      "requirement": "R-2",
      "test": "family_map_shares_def_for_bug_and_defect",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-087",
      "requirement": "R-3",
      "test": "setup_sets_codes_before_first_item",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-087",
      "requirement": "R-4",
      "test": "saved_code_map_offered_first",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-108",
      "requirement": "R-1",
      "test": "lessons::tests::an_enforced_lesson_keeps_its_check_and_its_record",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-108",
      "requirement": "R-2",
      "test": "lessons::tests::an_enforced_lesson_is_not_surfaced_and_does_not_decay",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-108",
      "requirement": "R-3",
      "test": "lessons::tests::a_lesson_whose_test_vanished_is_active_again",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-108",
      "requirement": "R-4",
      "test": "lessons::tests::an_unenforced_pitfall_is_listed_until_it_names_a_check_or_a_reason",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-108",
      "requirement": "R-5",
      "test": "cli_a_lesson_is_enforced_by_a_check_and_reopens_when_the_check_vanishes",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-110",
      "requirement": "R-1",
      "test": "prepared::tests::a_manual_check_keeps_its_evidence_and_its_source",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-112",
      "requirement": "R-1",
      "test": "gates::tests::a_small_feature_path_asks_only_for_its_own_conditions",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-112",
      "requirement": "R-2",
      "test": "gates::tests::a_small_feature_that_names_a_doc_meets_the_full_doc_gates",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-113",
      "requirement": "R-1",
      "test": "setupquestions::tests::the_question_set_is_the_core_set_plus_the_process_and_packs",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-113",
      "requirement": "R-2",
      "test": "setupquestions::tests::one_answers_file_gives_the_same_board_twice",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-113",
      "requirement": "R-3",
      "test": "setupquestions::tests::survey_and_conversation_answers_write_the_same_file",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-113",
      "requirement": "R-4",
      "test": "setupquestions::tests::detection_proposes_the_same_answers_every_run",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-113",
      "requirement": "R-6",
      "test": "cli_init_without_answers_prints_the_survey_address_and_waits_for_enter",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-113",
      "requirement": "R-7",
      "test": "setupquestions::tests::setup_wait_returns_with_the_question_and_reason_the_survey_raised",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-113",
      "requirement": "R-8",
      "test": "setupquestions::tests::the_agent_may_write_only_agent_drafted_fields",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-113",
      "requirement": "R-9",
      "test": "setupquestions::tests::a_reply_changes_the_survey_only_through_declared_effects",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-113",
      "requirement": "R-10",
      "test": "setupquestions::tests::apply_lists_each_agreement_with_its_source_and_skips_unconfirmed_ones",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-113",
      "requirement": "R-11",
      "test": "setupquestions::tests::conversation_mode_asks_the_survey_questions_in_the_same_order",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-114",
      "requirement": "R-1",
      "test": "flowsession::tests::a_session_resumes_at_its_step_after_a_restart",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-114",
      "requirement": "R-2",
      "test": "flowsession::tests::an_event_on_an_old_revision_is_refused_with_the_current_state",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-114",
      "requirement": "R-3",
      "test": "flowsession::tests::session_wait_returns_one_event_with_its_allowed_answers",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-114",
      "requirement": "R-4",
      "test": "flowsession::tests::an_answer_the_event_does_not_allow_is_refused",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-114",
      "requirement": "R-5",
      "test": "flowsession::tests::steps_without_an_agent_go_on_and_agent_steps_say_they_wait",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-114",
      "requirement": "R-6",
      "test": "flowsession::tests::server_and_conversation_runs_give_the_same_log",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-114",
      "requirement": "R-7",
      "test": "flowsession::tests::init_from_an_agent_connects_it_and_keeps_the_request_before_the_first_step",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-114",
      "requirement": "R-8",
      "test": "hooks::tests::an_agent_starting_beside_an_open_setup_session_joins_it",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-114",
      "requirement": "R-9",
      "test": "hooks::tests::a_chat_message_during_setup_is_answered_with_the_session_address",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-114",
      "requirement": "R-10",
      "test": "flowsession::tests::apply_hands_the_agent_a_summary_and_the_starting_request",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-114",
      "requirement": "R-11",
      "test": "flowsession::tests::conversation_mode_shows_only_the_session_steps",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-114",
      "requirement": "R-12",
      "test": "flowsession::tests::an_open_session_writes_nothing_to_the_board_until_apply",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-115",
      "requirement": "R-1",
      "test": "readiness::tests::the_agent_queue_names_each_held_step_with_its_command_and_what_it_unblocks",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-115",
      "requirement": "R-2",
      "test": "cli_session_start_and_stop_name_the_agents_queue",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-115",
      "requirement": "R-3",
      "test": "readiness::tests::a_decision_is_offered_once_its_last_held_step_is_done",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "MNT-021",
      "requirement": "R-1",
      "test": "a_test_board_under_a_kanbanr_marker_is_refused_before_the_cli_runs",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "MNT-021",
      "requirement": "R-2",
      "test": "testpaths::tests::paths_compare_equal_across_verbatim_and_linked_forms",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "MNT-021",
      "requirement": "R-3",
      "test": "readiness::tests::the_stage_entry_fixture_commits_docs_before_the_move",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "MNT-022",
      "requirement": "R-1",
      "test": "store::tests::any_item_survives_a_save_and_a_load",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "MNT-022",
      "requirement": "R-2",
      "test": "store::tests::any_sequence_of_moves_follows_the_allowed_transitions",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "MNT-022",
      "requirement": "R-3",
      "test": "report::tests::derived_counts_match_a_direct_count_of_any_history",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "MNT-023",
      "requirement": "R-1",
      "test": "architecture::tests::crate_dependencies_follow_the_declared_layers",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "MNT-023",
      "requirement": "R-2",
      "test": "architecture::tests::the_monitor_writes_only_through_the_verdict_entry_points",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "DEF-034",
      "requirement": "R-1",
      "test": "releases::tests::releases_are_listed_newest_first_by_version",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-034",
      "requirement": "R-1",
      "test": "local_mode::release_list_prints_newest_first",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-034",
      "requirement": "R-2",
      "test": "releases::tests::the_plan_button_names_the_release_and_the_stage",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-034",
      "requirement": "R-3",
      "test": "web::release_button_names_the_release_and_asks_first",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-034",
      "requirement": "R-4",
      "test": "releases::tests::undo_steps_the_newest_stage_back_and_deletes_a_branch_only_kanbanr_wrote",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-034",
      "requirement": "R-4",
      "test": "releases::tests::undo_refuses_a_tagged_pushed_or_main_moving_stage_and_a_foreign_commit",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-034",
      "requirement": "R-4",
      "test": "local_mode::release_undo_steps_a_mistaken_candidate_back_from_the_cli",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-034",
      "requirement": "R-5",
      "test": "origin::tests::release_undo_is_a_verdict_refused_to_claude",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-070",
      "requirement": "R-1",
      "test": "doctor::tests::a_path_that_leaves_docs_out_gets_no_docs_warning",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-070",
      "requirement": "R-2",
      "test": "doctor::tests::affects_docs_unknown_and_undeclared_reported",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-070",
      "requirement": "R-2",
      "test": "doctor::tests::an_item_that_links_docs_is_not_told_it_names_none",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-071",
      "requirement": "R-1",
      "test": "releases::tests::a_blocked_branch_step_reaches_the_plans_missing_list",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-071",
      "requirement": "R-1",
      "test": "web::release_disabled_button_says_why",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-071",
      "requirement": "R-2",
      "test": "releases::tests::an_existing_branch_at_the_base_lines_tip_is_adopted_not_blocked",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-071",
      "requirement": "R-2",
      "test": "local_mode::release_promote_adopts_an_identical_hand_made_branch",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-071",
      "requirement": "R-3",
      "test": "releases::tests::an_existing_branch_that_differs_from_the_base_is_refused_with_how_it_differs",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-071",
      "requirement": "R-4",
      "test": "releases::tests::undo_keeps_an_adopted_release_branch",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-072",
      "requirement": "R-1",
      "test": "docsbuilt::tests::a_test_only_commit_keeps_docs_folded",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-072",
      "requirement": "R-1",
      "test": "docsbuilt::tests::a_commit_to_shipped_code_or_a_named_doc_lapses_docs_folded",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-072",
      "requirement": "R-1",
      "test": "readiness::tests::a_docs_folded_signoff_lapses_when_the_branch_moves_on",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-072",
      "requirement": "R-2",
      "test": "docsbuilt::tests::a_rewritten_branch_still_lapses_docs_folded",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-072",
      "requirement": "R-3",
      "test": "docdrift::tests::a_test_only_commit_names_nothing",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-072",
      "requirement": "R-4",
      "test": "docdrift::tests::test_paths_are_told_by_folder_and_file_name",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-072",
      "requirement": "R-5",
      "test": "docdrift::tests::test_paths_are_told_by_folder_and_file_name",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-075",
      "requirement": "R-1",
      "test": "readiness::tests::affects_no_docs_silences_the_undeclared_docs_warning",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-075",
      "requirement": "R-1",
      "test": "models::tests::affects_no_docs_round_trips_and_is_outside_the_content",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-075",
      "requirement": "R-1",
      "test": "export::tests::feature_show_prints_why_an_item_changes_no_docs",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-075",
      "requirement": "R-2",
      "test": "readiness::tests::the_next_stage_warns_before_the_move_when_no_docs_are_declared",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-075",
      "requirement": "R-2",
      "test": "tests::the_move_into_a_docs_stage_warns_when_no_docs_are_declared",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "DEF-075",
      "requirement": "R-3",
      "test": "doctor::tests::undeclared_docs_warning_names_affects_no_docs",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-075",
      "requirement": "R-5",
      "test": "tests::the_move_into_a_docs_stage_warns_when_no_docs_are_declared",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "DEF-075",
      "requirement": "R-5",
      "test": "readiness::tests::the_next_stage_warns_before_the_move_when_no_docs_are_declared",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-075",
      "requirement": "R-6",
      "test": "web::check_feature_page_shows_why_an_item_changes_no_docs",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-076",
      "requirement": "R-2",
      "test": "local_mode::a_manual_result_for_an_item_before_its_build_stage_is_refused",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-076",
      "requirement": "R-2",
      "test": "prepared::tests::a_manual_test_record_is_not_prepared_for_an_item_before_its_build_stage",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-076",
      "requirement": "R-3",
      "test": "web::check_manual_check_offers_no_result_before_its_item_is_built",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-077",
      "requirement": "R-1",
      "test": "releasegates::tests::the_stage_that_moves_main_implies_items_merged",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-077",
      "requirement": "R-1",
      "test": "releases::tests::promote_to_main_is_not_ready_while_a_finished_fix_is_unmerged",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-077",
      "requirement": "R-1",
      "test": "releases::tests::a_patch_with_its_fix_merged_is_ready_for_main",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-077",
      "requirement": "R-2",
      "test": "releases::tests::the_unmerged_fix_names_the_move_that_integrates_it",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-077",
      "requirement": "R-3",
      "test": "tests::integrating_a_planned_item_into_its_open_release_needs_no_reason",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "DEF-077",
      "requirement": "R-3",
      "test": "tests::a_planned_item_with_no_branch_still_needs_a_reason_to_end",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "DEF-077",
      "requirement": "R-4",
      "test": "local_mode::release_stages_show_the_implied_items_merged",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-077",
      "requirement": "R-5",
      "test": "releases::tests::an_implied_condition_is_marked_implied_on_the_plan",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-077",
      "requirement": "R-5",
      "test": "local_mode::release_stages_show_the_implied_items_merged",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-077",
      "requirement": "R-5",
      "test": "web::check_release_action_marks_an_implied_check",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-078",
      "requirement": "R-1",
      "test": "releases::tests::patch_release_notes_show_parent_and_additions",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-078",
      "requirement": "R-1",
      "test": "releaseprep::tests::a_relative_link_reaches_the_parents_notes",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-078",
      "requirement": "R-2",
      "test": "releases::tests::a_merge_into_the_release_drafts_untouched_notes_again",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-078",
      "requirement": "R-2",
      "test": "releases::tests::notes_written_by_hand_are_never_drafted_again",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-078",
      "requirement": "R-3",
      "test": "releases::tests::preparing_again_replaces_a_stale_untouched_draft",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-078",
      "requirement": "R-4",
      "test": "releases::tests::the_plan_warns_when_the_draft_notes_are_stale",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-078",
      "requirement": "R-5",
      "test": "releases::tests::patch_release_notes_show_parent_and_additions",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-079",
      "requirement": "R-1",
      "test": "origin::the_image_health_check_request_passes_the_host_check",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-079",
      "requirement": "R-1",
      "test": "image: a serving monitor reports healthy",
      "state": "red",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "DEF-079",
      "requirement": "R-2",
      "test": "origin::a_request_for_another_host_is_refused",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-079",
      "requirement": "R-2",
      "test": "origin::the_image_health_check_request_passes_the_host_check",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-080",
      "requirement": "R-1",
      "test": "git::tests::file_history_names_the_folder_and_says_it_is_not_a_repository",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-080",
      "requirement": "R-1",
      "test": "git::tests::an_owner_refusal_is_named_as_another_users_repository",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-080",
      "requirement": "R-1",
      "test": "git::tests::a_repository_with_no_commits_has_an_empty_history",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-080",
      "requirement": "R-1",
      "test": "git::tests::a_walk_that_cannot_read_a_commit_is_reported_incomplete",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-080",
      "requirement": "R-2",
      "test": "decisions::tests::an_unreadable_history_reads_as_unverifiable_not_as_not_granted",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-080",
      "requirement": "R-2",
      "test": "decisions::tests::a_verdict_under_a_grant_whose_history_cannot_be_read_is_refused_naming_the_reason",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-080",
      "requirement": "R-2",
      "test": "web::check_review_page_says_a_grant_cannot_be_checked_and_why",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-080",
      "requirement": "R-3",
      "test": "releases::tests::notes_templates_fall_back_to_todays_when_the_history_cannot_be_read",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-080",
      "requirement": "R-4",
      "test": "decisions::tests::a_verdict_under_a_grant_whose_history_cannot_be_read_is_refused_naming_the_reason",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-081",
      "requirement": "R-1",
      "test": "web::check_pages_never_fetch_the_whole_board",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-081",
      "requirement": "R-1",
      "test": "monitor_reads::the_shell_and_link_index_read_only_the_compact_index",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-081",
      "requirement": "R-2",
      "test": "monitorindex::tests::the_index_carries_card_fields_and_no_bodies",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-081",
      "requirement": "R-2",
      "test": "monitorindex::tests::an_empty_board_has_an_empty_index",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-081",
      "requirement": "R-2",
      "test": "monitorindex::tests::one_item_reads_with_its_spec_and_a_status_slice_without_specs",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-081",
      "requirement": "R-2",
      "test": "monitorindex::tests::a_time_is_cut_to_the_second",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-081",
      "requirement": "R-3",
      "test": "monitor_reads::json_reads_are_gzipped_when_asked_and_the_event_stream_is_not",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-081",
      "requirement": "R-4",
      "test": "monitor_reads::an_unchanged_read_revalidates_as_not_modified",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-081",
      "requirement": "R-4",
      "test": "memo::tests::a_stamp_changes_with_a_board_event_a_commit_or_the_day",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-081",
      "requirement": "R-5",
      "test": "monitor_reads::a_board_write_changes_the_etag_of_its_project_only",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-081",
      "requirement": "R-5",
      "test": "memo::tests::a_body_computed_before_a_change_is_never_served_after_it",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-081",
      "requirement": "R-6",
      "test": "memo::tests::two_requests_at_one_stamp_compute_once",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-081",
      "requirement": "R-6",
      "test": "memo::tests::the_memo_evicts_the_least_recently_used_beyond_its_byte_cap",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-081",
      "requirement": "R-7",
      "test": "watcher::tests::a_changed_path_maps_to_its_slice_tags",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-081",
      "requirement": "R-7",
      "test": "watcher::tests::a_burst_of_changes_sends_one_slices_event",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-081",
      "requirement": "R-7",
      "test": "monitor_reads::the_event_stream_still_sends_changed_and_adds_slices",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-081",
      "requirement": "R-8",
      "test": "web::check_cache_rereads_only_matching_slices",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-081",
      "requirement": "R-8",
      "test": "web::check_cache_shares_one_request_per_url",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-081",
      "requirement": "R-9",
      "test": "web::check_query_keeps_loading_apart_from_empty",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-081",
      "requirement": "R-10",
      "test": "monitor_reads::reads_on_a_board_this_size_stay_within_the_byte_budget",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-081",
      "requirement": "R-12",
      "test": "openapi::tests::the_monitor_read_routes_are_public_and_described",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-081",
      "requirement": "R-13",
      "test": "memo::tests::a_code_repository_read_is_restamped_by_its_head_and_every_thirty_seconds",
      "state": "green",
      "found": false,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-082",
      "requirement": "R-1",
      "test": "web::check_contrast_pairs",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-082",
      "requirement": "R-2",
      "test": "web::check_min_font_size",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-082",
      "requirement": "R-3",
      "test": "web::check_focus_visible",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-082",
      "requirement": "R-4",
      "test": "web::check_markdown_demotes_headings_below_the_page_title",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-082",
      "requirement": "R-4",
      "test": "web::check_one_h1_per_page",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-082",
      "requirement": "R-5",
      "test": "web::check_cards_and_rows_have_headings",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-082",
      "requirement": "R-6",
      "test": "web::check_text_alternatives_for_dot_icons_and_inputs",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-082",
      "requirement": "R-8",
      "test": "web::check_contrast_fixes_are_the_chosen_values",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-082",
      "requirement": "R-9",
      "test": "web::check_live_dot_says_live_or_reconnecting",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-085",
      "requirement": "R-1",
      "test": "scm::tests::the_setup_window_takes_only_the_setup_files",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-085",
      "requirement": "R-1",
      "test": "scm::tests::a_refusal_with_both_hints_names_no_one_exception",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-086",
      "requirement": "R-1",
      "test": "skill::tests::skill_sets_manual_and_walkthrough_tests_apart_from_the_runner_rule",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-088",
      "requirement": "R-1",
      "test": "releaseprep::tests::a_body_with_its_own_heading_leaves_one_heading",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-088",
      "requirement": "R-1",
      "test": "releaseprep::tests::a_body_without_a_heading_is_filled_as_before",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-088",
      "requirement": "R-2",
      "test": "releaseprep::tests::one_write_removes_later_copies_of_the_section",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-088",
      "requirement": "R-2",
      "test": "releases::tests::a_changelog_write_repairs_a_tripled_section_and_says_so",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-088",
      "requirement": "R-2",
      "test": "local_mode::release_notes_changelog_says_it_removed_duplicate_sections",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-089",
      "requirement": "R-3",
      "test": "prepared::tests::a_manual_test_record_carries_its_check_id",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-089",
      "requirement": "R-3",
      "test": "web::check_review_page_shows_a_results_check_id",
      "state": "green",
      "found": true,
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "DEF-089",
      "requirement": "R-5",
      "test": "web::check_review_page_shows_a_results_check_id",
      "state": "green",
      "found": true,
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "DEF-090",
      "requirement": "R-1",
      "test": "web::check_review_page_shows_a_rejected_outcome_and_hides_the_form",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-090",
      "requirement": "R-2",
      "test": "web::check_prepared_panel_sends_one_request_per_click_until_it_returns",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-091",
      "requirement": "R-1",
      "test": "coderepo::tests::changed_since_fork_reads_a_merged_branch_from_its_fork_point",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-091",
      "requirement": "R-1",
      "test": "docsbuilt::tests::a_branch_merged_into_its_release_still_reads_its_changed_docs_as_built",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-091",
      "requirement": "R-2",
      "test": "docsbuilt::tests::a_merged_branch_that_changed_nothing_still_reads_as_not_built",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-091",
      "requirement": "R-2",
      "test": "coderepo::tests::changed_files_lists_what_a_branch_changed_since_the_merge_base",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-092",
      "requirement": "R-1",
      "test": "claude::tests::a_change_confined_to_any_generated_block_is_a_block_only_change",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-092",
      "requirement": "R-1",
      "test": "coderepo::tests::a_katalogr_block_refresh_is_read_from_the_index_and_the_tree",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-092",
      "requirement": "R-1",
      "test": "local_mode::a_katalogr_block_refresh_commits_on_main_and_an_author_edit_does_not",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-092",
      "requirement": "R-2",
      "test": "claude::tests::a_generated_block_is_read_by_its_whole_markers",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-092",
      "requirement": "R-2",
      "test": "local_mode::a_katalogr_block_refresh_commits_on_main_and_an_author_edit_does_not",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-092",
      "requirement": "R-2",
      "test": "claude::tests::a_block_only_change_leaves_the_authors_text_alone",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-092",
      "requirement": "R-3",
      "test": "claude::tests::a_change_confined_to_any_generated_block_is_a_block_only_change",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-093",
      "requirement": "R-1",
      "test": "local_mode::the_session_summary_of_a_400_item_board_stays_under_budget",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-093",
      "requirement": "R-1",
      "test": "recover::tests::sections_are_dropped_lowest_first_to_fit_the_budget",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-093",
      "requirement": "R-2",
      "test": "recover::tests::every_in_progress_item_is_named_even_when_titles_are_cut",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-093",
      "requirement": "R-2",
      "test": "local_mode::the_session_summary_of_a_400_item_board_stays_under_budget",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-093",
      "requirement": "R-3",
      "test": "local_mode::an_empty_boards_session_summary_keeps_its_full_form",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-093",
      "requirement": "R-4",
      "test": "hooks::tests::the_session_start_scripts_print_the_budgeted_summary",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-093",
      "requirement": "R-5",
      "test": "local_mode::the_session_summary_of_a_400_item_board_stays_under_budget",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-093",
      "requirement": "R-5",
      "test": "hooks::tests::the_session_start_scripts_print_the_budgeted_summary",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-095",
      "requirement": "R-1",
      "test": "releasegates::tests::stages_asking_a_gate_follow_gate_passed_and_tag_passed",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-095",
      "requirement": "R-1",
      "test": "releasegates::tests::a_stage_gate_from_the_baseline_counts_as_asking_for_the_gate",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-095",
      "requirement": "R-1",
      "test": "prepared::tests::preparing_a_gate_no_stage_asks_for_warns_and_names_the_stages",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-095",
      "requirement": "R-1",
      "test": "local_mode::prepare_gate_warns_when_no_stage_asks_for_it",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-095",
      "requirement": "R-2",
      "test": "prepared::tests::a_gate_result_is_listed_with_its_release_and_the_stages_that_ask_for_it",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-095",
      "requirement": "R-2",
      "test": "web::check_releases_page_lists_prepared_records_no_form_shows",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-095",
      "requirement": "R-3",
      "test": "prepared::tests::a_gate_result_from_before_the_cut_reads_as_stale",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-095",
      "requirement": "R-3",
      "test": "prepared::tests::a_gate_result_for_a_commit_the_branch_moved_past_reads_as_stale",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-095",
      "requirement": "R-4",
      "test": "prepared::tests::preparing_a_gate_no_stage_asks_for_warns_and_names_the_stages",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-095",
      "requirement": "R-4",
      "test": "local_mode::prepare_gate_warns_when_no_stage_asks_for_it",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-095",
      "requirement": "R-5",
      "test": "web::check_releases_page_lists_prepared_records_no_form_shows",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-096",
      "requirement": "R-1",
      "test": "gitdrift::tests::a_finished_items_branch_held_only_by_its_own_scope_is_listed",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-096",
      "requirement": "R-1",
      "test": "local_mode::git_tidy_names_the_scope_left_on_a_finished_item",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-096",
      "requirement": "R-2",
      "test": "gitdrift::tests::a_live_scope_on_unfinished_work_still_holds_its_branch",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-096",
      "requirement": "R-3",
      "test": "gitdrift::tests::an_item_branch_merged_through_a_release_is_listed",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-096",
      "requirement": "R-4",
      "test": "local_mode::git_tidy_names_the_scope_left_on_a_finished_item",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-097",
      "requirement": "R-1",
      "test": "claude::tests::gitignore_covers_asks_git_for_every_pattern_form",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-097",
      "requirement": "R-2",
      "test": "claude::tests::a_rule_is_added_to_settings_local_without_touching_the_rest",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-097",
      "requirement": "R-3",
      "test": "claude::tests::gitignore_covers_asks_git_for_every_pattern_form",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-101",
      "requirement": "R-1",
      "test": "hooks::tests::the_hook_scripts_expand_arrays_the_bash_3_2_way",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-101",
      "requirement": "R-1",
      "test": "hooks::tests::the_session_start_scripts_print_the_budgeted_summary",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-102",
      "requirement": "R-1",
      "test": "git::tests::commit_write_waits_out_a_held_index_lock",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-102",
      "requirement": "R-1",
      "test": "git::tests::commit_write_retries_when_head_moved_under_it",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-102",
      "requirement": "R-1",
      "test": "write::tests::a_write_whose_commit_meets_a_locked_index_waits_and_commits",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-102",
      "requirement": "R-2",
      "test": "git::tests::commit_write_gives_up_after_its_wait_and_names_the_lock",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-102",
      "requirement": "R-2",
      "test": "git::tests::restore_to_head_puts_back_changed_and_removes_new_files",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-102",
      "requirement": "R-2",
      "test": "write::tests::a_write_whose_commit_cannot_be_made_leaves_the_board_as_it_was",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-102",
      "requirement": "R-2",
      "test": "write::tests::a_dispatch_that_fails_halfway_leaves_the_board_as_it_was",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-102",
      "requirement": "R-2",
      "test": "local_mode::a_write_that_cannot_commit_exits_non_zero_and_changes_nothing",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-102",
      "requirement": "R-3",
      "test": "coderepo::tests::a_read_never_rewrites_the_index",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-102",
      "requirement": "R-4",
      "test": "write::tests::a_write_waits_for_the_lock_at_most_its_bound_and_names_the_holder",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-102",
      "requirement": "R-5",
      "test": "local_mode::a_write_killed_at_each_step_is_committed_once_or_not_at_all",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-102",
      "requirement": "R-5",
      "test": "writejournal::tests::recover_after_a_commit_only_clears_the_journal",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-102",
      "requirement": "R-5",
      "test": "writejournal::tests::recover_restores_only_what_the_dead_write_changed",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-102",
      "requirement": "R-5",
      "test": "writejournal::tests::the_journal_lives_in_the_git_dir_and_is_never_tracked",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-102",
      "requirement": "R-5",
      "test": "write::tests::a_write_after_a_dead_one_reports_what_was_put_back",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-102",
      "requirement": "R-6",
      "test": "local_mode::concurrent_writers_and_readers_commit_every_write_exactly_once",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-102",
      "requirement": "R-7",
      "test": "write::tests::changes_made_outside_kanbanr_are_named_in_the_commit_that_takes_them",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-102",
      "requirement": "R-8",
      "test": "prepared::tests::a_text_check_still_settles_after_a_task_or_test_write_on_its_target",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-102",
      "requirement": "R-8",
      "test": "prepared::tests::a_text_check_lapses_when_its_target_text_changes",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-102",
      "requirement": "R-8",
      "test": "prepared::tests::a_text_check_still_settles_after_its_target_item_moves",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-102",
      "requirement": "R-9",
      "test": "prepared::tests::a_record_made_before_text_hashes_settles_while_the_text_is_unchanged",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-102",
      "requirement": "R-9",
      "test": "prepared::tests::a_settlement_made_before_this_version_covers_a_flag_with_no_edits",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-104",
      "requirement": "R-1",
      "test": "readiness::tests::a_delegated_signoff_is_not_counted_as_the_persons",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-104",
      "requirement": "R-2",
      "test": "readiness::tests::an_expired_delegation_returns_the_gap_to_the_person",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-104",
      "requirement": "R-3",
      "test": "web::check_card_shows_delegated_gaps_as_claudes",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-104",
      "requirement": "R-4",
      "test": "web::check_needs_you_leaves_out_delegated_gaps",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-104",
      "requirement": "R-4",
      "test": "local_mode::session_start_counts_only_the_persons_decisions",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-104",
      "requirement": "R-5",
      "test": "web::check_needs_you_in_delegated_mode_reads_yours_decided_held",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-104",
      "requirement": "R-6",
      "test": "web::check_needs_you_warns_when_a_delegation_ends_soon",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-105",
      "requirement": "R-1",
      "test": "docsbuilt::tests::a_doc_written_in_an_earlier_merged_wave_reads_as_built",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-105",
      "requirement": "R-1",
      "test": "docsbuilt::tests::a_doc_touched_by_a_refs_commit_on_another_branch_reads_as_built",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-105",
      "requirement": "R-1",
      "test": "docsbuilt::tests::a_commit_under_an_earlier_code_counts_for_the_item",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-105",
      "requirement": "R-2",
      "test": "docsbuilt::tests::a_branch_merged_into_its_release_still_reads_its_changed_docs_as_built",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-105",
      "requirement": "R-2",
      "test": "docsbuilt::tests::an_unmerged_commit_without_a_trailer_on_the_branch_still_counts",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-105",
      "requirement": "R-3",
      "test": "docsbuilt::tests::a_merged_branch_that_changed_nothing_still_reads_as_not_built",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-105",
      "requirement": "R-3",
      "test": "docsbuilt::tests::a_refs_commit_before_the_build_stage_does_not_count",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-105",
      "requirement": "R-3",
      "test": "docsbuilt::tests::another_items_commit_through_a_catch_up_merge_does_not_count",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-105",
      "requirement": "R-4",
      "test": "docsbuilt::tests::a_doc_listed_under_its_old_path_is_judged_at_its_new_path",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-105",
      "requirement": "R-4",
      "test": "docsbuilt::tests::a_signoff_pins_and_lapses_on_the_moved_path",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-105",
      "requirement": "R-4",
      "test": "docsbuilt::tests::a_chain_of_renames_is_followed_to_the_path_today",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-105",
      "requirement": "R-5",
      "test": "docsbuilt::tests::a_name_that_is_no_file_says_so",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-105",
      "requirement": "R-6",
      "test": "docsbuilt::tests::the_repository_docs_cost_one_log_and_at_most_one_rename_log",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-106",
      "requirement": "R-1",
      "test": "reviewgroups::tests::the_outline_names_every_group_the_config_can_have",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-106",
      "requirement": "R-1",
      "test": "review_groups::the_outline_answers_from_config_alone",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-106",
      "requirement": "R-1",
      "test": "web::check_review_tabs_merge_outline_and_counts",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-106",
      "requirement": "R-1",
      "test": "web::check_review_draws_groups_before_counts",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-106",
      "requirement": "R-1",
      "test": "web::check_tabs_draw_a_pending_count",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-106",
      "requirement": "R-2",
      "test": "web::check_data_cache_records_when_a_read_started",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-106",
      "requirement": "R-2",
      "test": "web::check_still_working_shows_elapsed_seconds",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-106",
      "requirement": "R-3",
      "test": "web::check_data_cache_never_starts_a_second_read_of_a_url_in_flight",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-106",
      "requirement": "R-3",
      "test": "web::check_review_page_reads_only_through_the_cache",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-106",
      "requirement": "R-4",
      "test": "memo::tests::a_code_read_is_kept_while_the_code_repository_is_unchanged",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-106",
      "requirement": "R-4",
      "test": "memo::tests::an_uncommitted_code_edit_changes_the_stamp_at_the_next_recheck",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-106",
      "requirement": "R-4",
      "test": "memo::tests::a_read_slower_than_the_recheck_is_served_from_the_memo_next_time",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-106",
      "requirement": "R-4",
      "test": "coderepo::tests::fingerprint_moves_with_a_commit_a_ref_or_an_uncommitted_edit",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-106",
      "requirement": "R-4",
      "test": "coderepo::tests::fingerprint_is_stable_while_nothing_changes",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-106",
      "requirement": "R-5",
      "test": "reviewgroups::tests::one_revision_computes_the_queue_once",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-106",
      "requirement": "R-5",
      "test": "reviewgroups::tests::a_board_or_code_change_computes_it_again",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-106",
      "requirement": "R-5",
      "test": "git::tests::one_revision_walks_history_once_for_every_path_asked",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-106",
      "requirement": "R-5",
      "test": "git::tests::a_new_head_walks_again",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-106",
      "requirement": "R-5",
      "test": "review::tests::the_queue_walks_board_history_once_for_every_docs_folded_item",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-106",
      "requirement": "R-6",
      "test": "git::tests::path_history_last_change_matches_git_log_one",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-106",
      "requirement": "R-6",
      "test": "git::tests::path_history_versions_follow_renames_as_git_log_follow",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-106",
      "requirement": "R-6",
      "test": "docdrift::tests::shared_context_gives_the_flags_of_flags_for_item",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-106",
      "requirement": "R-6",
      "test": "docdrift::tests::one_code_log_attributes_changes_as_per_item_logs",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-106",
      "requirement": "R-6",
      "test": "decisions::tests::grant_provenance_from_shared_history_matches_file_history",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-106",
      "requirement": "R-6",
      "test": "reviewgroups::tests::summary_slices_and_queue_match_the_unshared_answers",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-106",
      "requirement": "R-7",
      "test": "prepared::tests::judging_every_record_loads_the_board_once",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-106",
      "requirement": "R-8",
      "test": "reviewgroups::perf::the_summary_answers_cold_within_budget",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/reviewgroups.rs"
      ]
    },
    {
      "code": "DEF-106",
      "requirement": "R-9",
      "test": "review_groups::the_summary_and_a_group_slice_meet_their_budgets",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-106",
      "requirement": "R-10",
      "test": "reviewgroups::perf::the_outline_answers_cold_within_budget",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/reviewgroups.rs"
      ]
    },
    {
      "code": "DEF-106",
      "requirement": "R-10",
      "test": "web::check_review_draws_groups_before_counts",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-107",
      "requirement": "R-1",
      "test": "local_mode::signoff_by_the_person_prints_the_person_when_an_earlier_signoff_was_delegated",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-107",
      "requirement": "R-1",
      "test": "tests::recorded_by_reads_the_named_signoff",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-cli/src/main.rs"
      ]
    },
    {
      "code": "DEF-107",
      "requirement": "R-1",
      "test": "local_mode::signoff_under_a_delegation_still_prints_claude_under_it",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-109",
      "requirement": "R-1",
      "test": "background::tests::a_daemon_warms_the_projects_its_boards_hold",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-109",
      "requirement": "R-1",
      "test": "background::tests::a_marker_project_no_board_holds_is_neither_warmed_nor_warned_of",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-110",
      "requirement": "R-1",
      "test": "passes::tests::a_payload_that_approves_one_and_declines_one_gives_both",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-110",
      "requirement": "R-1",
      "test": "decisions_heard_reports_a_declined_question_beside_an_approved_one",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-110",
      "requirement": "R-2",
      "test": "passes::tests::an_approving_answer_makes_a_matching_one_time_pass",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-110",
      "requirement": "R-2",
      "test": "decisions_heard_makes_a_pass_and_the_verdict_uses_it_once",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-111",
      "requirement": "R-1",
      "test": "reviewgroups::tests::a_tests_only_approve_row_carries_the_pill",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-111",
      "requirement": "R-1",
      "test": "web::check_review_tests_only_rows_show_the_pill",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-111",
      "requirement": "R-2",
      "test": "web::check_review_tests_only_rows_select_together",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-112",
      "requirement": "R-1",
      "test": "web::check_review_a_row_names_its_state_once",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-112",
      "requirement": "R-2",
      "test": "web::check_review_a_row_names_its_state_once",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-112",
      "requirement": "R-2",
      "test": "web::check_review_tests_only_rows_show_the_pill",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-112",
      "requirement": "R-2",
      "test": "reviewgroups::tests::waiting_decisions_are_grouped_by_the_decision_they_need",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-113",
      "requirement": "R-1",
      "test": "web::check_manual_checks_say_what_they_are_for",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-113",
      "requirement": "R-2",
      "test": "web::check_manual_checks_split_the_rest_by_release",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-113",
      "requirement": "R-2",
      "test": "reviewgroups::tests::the_manual_slice_names_the_shipped_releases",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-113",
      "requirement": "R-6",
      "test": "origin::tests::retiring_a_manual_check_is_the_persons_own",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-113",
      "requirement": "R-6",
      "test": "prepared::tests::a_retirement_is_prepared_with_its_reason_and_confirmed_by_the_person",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-113",
      "requirement": "R-6",
      "test": "prepare_test_retired_needs_a_note_and_a_shipped_release",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-113",
      "requirement": "R-7",
      "test": "reviewgroups::tests::retire_over_a_selection_keeps_one_reason_for_each",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-113",
      "requirement": "R-7",
      "test": "web::check_manual_shipped_checks_retire_together",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-113",
      "requirement": "R-7",
      "test": "web::check_manual_a_shipped_row_selects_for_retire",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-118",
      "requirement": "R-1",
      "test": "test_pipeline_practices.Release.test_every_cached_image_build_refreshes_the_package_layer_per_run",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-118",
      "requirement": "R-2",
      "test": "test_pipeline_practices.Release.test_every_cached_image_build_refreshes_the_package_layer_per_run",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-120",
      "requirement": "R-1",
      "test": "tests::review_ui_serves_the_embedded_monitor_not_a_checkouts_web_dist",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-cli/src/main.rs"
      ]
    },
    {
      "code": "DOC-011",
      "requirement": "R-1",
      "test": "test_guides.ProcessTests.every_with_claude_guide_says_a_granted_delegation_waits_for_the_mode",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DOC-011",
      "requirement": "R-2",
      "test": "test_guides.ProcessTests.every_with_claude_guide_says_a_granted_delegation_waits_for_the_mode",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-004",
      "requirement": "R-1",
      "test": "picks::tests::an_item_resolves_to_its_merge_commit_then_its_branch_tip",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-004",
      "requirement": "R-1",
      "test": "picks::tests::a_closed_sprint_resolves_to_its_closing_commit_and_a_running_one_to_its_branch",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-004",
      "requirement": "R-1",
      "test": "picks::tests::a_release_resolves_to_its_tag_commit_or_its_branch",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-004",
      "requirement": "R-1",
      "test": "picks::tests::main_and_the_working_tree_resolve_and_the_working_tree_carries_the_dirty_hash",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-004",
      "requirement": "R-1",
      "test": "picks::tests::an_unresolvable_pick_says_why",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-004",
      "requirement": "R-2",
      "test": "repodocs::tests::a_doc_is_read_from_git_at_a_commit_with_nothing_checked_out",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-004",
      "requirement": "R-2",
      "test": "repodocs::tests::a_doc_at_the_working_tree_is_read_from_disk_and_says_so",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-004",
      "requirement": "R-2",
      "test": "repodocs::tests::a_path_outside_the_repository_is_refused",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-004",
      "requirement": "R-2",
      "test": "view_daemon::repo_doc_routes_answer_at_a_position_and_say_what_they_read",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-004",
      "requirement": "R-3",
      "test": "web::position",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-004",
      "requirement": "R-4",
      "test": "repodocs::tests::a_doc_missing_at_a_position_says_so_and_whether_main_has_it",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-004",
      "requirement": "R-4",
      "test": "web::position",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-004",
      "requirement": "R-5",
      "test": "gitmodel::tests::integrating_an_item_records_its_merge_commit_on_the_transition",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-004",
      "requirement": "R-5",
      "test": "gitmodel::tests::closing_a_sprint_records_its_closing_commit",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-004",
      "requirement": "R-5",
      "test": "coderepo::tests::merge_commit_for_finds_the_merge_naming_the_item",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-004",
      "requirement": "R-6",
      "test": "refs::tests::a_relative_link_under_docs_is_a_repository_doc",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-004",
      "requirement": "R-6",
      "test": "doctor::tests::a_repository_link_is_checked_at_the_items_position",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-004",
      "requirement": "R-6",
      "test": "doctor::tests::repository_links_are_not_checked_without_a_repository_and_doctor_says_so_once",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-004",
      "requirement": "R-6",
      "test": "local_mode::doctor_checks_repository_links_at_the_items_position",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-004",
      "requirement": "R-7",
      "test": "dispatch::tests::a_signoff_given_with_the_repository_records_its_position_and_each_docs_blob",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-004",
      "requirement": "R-7",
      "test": "models::tests::a_signoff_without_a_position_reads_back_unchanged",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-004",
      "requirement": "R-7",
      "test": "web::position",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-004",
      "requirement": "R-8",
      "test": "local_mode::doc_show_at_reads_a_repository_doc_at_an_item_a_sprint_a_release_and_main",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-004",
      "requirement": "R-8",
      "test": "web::position",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-004",
      "requirement": "R-9",
      "test": "repodocs::tests::a_failed_read_changes_nothing_and_names_the_reason",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-004",
      "requirement": "R-10",
      "test": "web::position_picker_sits_in_the_docs_page_header_as_a_select",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-005",
      "requirement": "R-1",
      "test": "facts::tests::a_facts_record_round_trips_and_refuses_unknown_values",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-005",
      "requirement": "R-1",
      "test": "local_mode::facts_set_and_show_round_trip",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-005",
      "requirement": "R-2",
      "test": "facts::tests::the_same_answers_give_the_same_rev",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-005",
      "requirement": "R-3",
      "test": "project::tests::manifests_suggest_the_facts",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-005",
      "requirement": "R-3",
      "test": "local_mode::where_suggests_the_facts_and_asks_for_them",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-005",
      "requirement": "R-4",
      "test": "catalog::tests::rows_parse_and_validate",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-005",
      "requirement": "R-4",
      "test": "tests::set_catalog_refuses_invalid_rows",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FTR-005",
      "requirement": "R-5",
      "test": "catalog::tests::the_starter_catalog_is_valid_and_every_question_has_a_row",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-005",
      "requirement": "R-5",
      "test": "local_mode::catalog_init_writes_the_starter_and_refuses_twice",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-005",
      "requirement": "R-6",
      "test": "catalog::tests::applicability_follows_the_facts_and_overrides",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-005",
      "requirement": "R-6",
      "test": "catalog::tests::switching_a_row_off_needs_a_reason",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-005",
      "requirement": "R-7",
      "test": "catalog::tests::status_is_derived_from_board_files_and_names_the_gaps",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-005",
      "requirement": "R-7",
      "test": "catalog::tests::the_same_board_gives_the_same_status_bytes",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-005",
      "requirement": "R-7",
      "test": "tests::the_catalog_route_answers_with_the_same_status_as_the_command",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FTR-005",
      "requirement": "R-8",
      "test": "catalog::tests::no_catalog_no_effect",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-005",
      "requirement": "R-8",
      "test": "local_mode::catalog_is_silent_without_one",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-005",
      "requirement": "R-9",
      "test": "doctor::tests::doctor_reports_missing_facts_and_unsourced_rows",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-005",
      "requirement": "R-10",
      "test": "web::catalog",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-005",
      "requirement": "R-11",
      "test": "catalog::tests::the_skill_and_the_guide_name_the_facts_questions_and_the_catalog_commands",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-005",
      "requirement": "R-12",
      "test": "catalog::tests::status_reads_each_source_once_within_budget",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-005",
      "requirement": "R-13",
      "test": "web::catalog_sits_under_records_in_the_navigation",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-006",
      "requirement": "R-1",
      "test": "systembaseline::tests::init_lists_the_applying_system_rows_and_needs_a_catalog",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-006",
      "requirement": "R-1",
      "test": "local_mode::baseline_init_turns_the_build_gate_on",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-006",
      "requirement": "R-2",
      "test": "systembaseline::tests::acceptance_pins_each_source_and_is_refused_while_a_row_has_none",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-006",
      "requirement": "R-2",
      "test": "system_baseline::accepting_the_system_baseline_on_the_monitor_records_the_person_and_the_pins",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-006",
      "requirement": "R-3",
      "test": "origin::tests::claude_is_refused_every_verdict_and_a_person_none",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-006",
      "requirement": "R-3",
      "test": "prepared::tests::a_prepared_system_baseline_confirms_into_the_acceptance_route_and_goes_stale_when_a_source_changes",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-006",
      "requirement": "R-4",
      "test": "readiness::tests::system_system_baseline_accepted_gate",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-006",
      "requirement": "R-4",
      "test": "tests::the_first_build_waits_for_the_system_baseline",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FTR-006",
      "requirement": "R-5",
      "test": "method::tests::the_system_baseline_part_lands_on_the_build_role_and_leaves_an_existing_config_alone",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-006",
      "requirement": "R-5",
      "test": "method::tests::remove_all_restores_the_bare_preset",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-006",
      "requirement": "R-6",
      "test": "systembaseline::tests::state_is_derived_and_names_the_changed_rows",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-006",
      "requirement": "R-6",
      "test": "tests::the_system_baseline_route_answers_with_the_same_state_as_the_command",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FTR-006",
      "requirement": "R-7",
      "test": "design::tests::every_kind_has_a_skeleton_whose_headings_are_its_required_sections",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-006",
      "requirement": "R-7",
      "test": "readiness::tests::design_sections_gate_scales_by_kind",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-006",
      "requirement": "R-7",
      "test": "readiness::tests::the_guides_check_table_matches_process_checks",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-006",
      "requirement": "R-8",
      "test": "catalog::tests::views_changed_are_derived_from_docs_and_named_rows",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-006",
      "requirement": "R-8",
      "test": "doctor::tests::unknown_affects_views_reported",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-006",
      "requirement": "R-8",
      "test": "models::tests::affects_views_round_trips_and_does_not_lapse_approval",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-006",
      "requirement": "R-9",
      "test": "review::tests::the_design_review_entry_names_the_system_baseline_rows_the_item_changes",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-006",
      "requirement": "R-10",
      "test": "web::system_baseline",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-006",
      "requirement": "R-11",
      "test": "design::tests::the_skill_names_the_setup_order_and_each_kinds_skeleton",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-006",
      "requirement": "R-12",
      "test": "reviewgroups::tests::the_system_baseline_acceptance_is_its_own_group",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-006",
      "requirement": "R-12",
      "test": "web::system_baseline",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-016",
      "requirement": "R-1",
      "test": "katalogr::query::tests::the_shared_query_block_file_is_accepted_and_rejected_as_marked",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-016",
      "requirement": "R-1",
      "test": "katalogr::query::tests::query_blocks_are_found_with_their_lines_and_not_inside_other_fences",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-016",
      "requirement": "R-2",
      "test": "dispatch::tests::a_doc_write_reports_bad_query_blocks_and_still_writes",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-016",
      "requirement": "R-2",
      "test": "doctor::tests::doctor_lists_bad_query_blocks",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-016",
      "requirement": "R-3",
      "test": "katalogr::docviews::tests::doc_views_ask_each_block_at_the_position_and_keep_the_answer",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-016",
      "requirement": "R-3",
      "test": "view_daemon::the_doc_views_route_answers_through_a_fake_katalogr",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-016",
      "requirement": "R-4",
      "test": "katalogr::client::tests::capabilities_are_read_by_name_and_unknown_fields_are_ignored",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-016",
      "requirement": "R-5",
      "test": "katalogr::client::tests::an_absent_or_older_katalogr_is_reported_plainly",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-016",
      "requirement": "R-5",
      "test": "katalogr::docviews::tests::a_position_no_context_holds_names_the_missing_position",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-016",
      "requirement": "R-5",
      "test": "web::doc_views_show_source_when_katalogr_is_absent",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-016",
      "requirement": "R-6",
      "test": "web::doc_views_draw_with_pele_and_show_position_and_id",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-016",
      "requirement": "R-7",
      "test": "releases::tests::the_cut_stores_a_katalogr_snapshot_in_the_cut_commit",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-016",
      "requirement": "R-7",
      "test": "local_mode::a_cut_with_a_stub_katalogr_saves_the_snapshot_and_names_its_repos",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-016",
      "requirement": "R-8",
      "test": "releases::tests::a_cut_without_katalogr_ships_and_records_why_there_is_no_snapshot",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-016",
      "requirement": "R-8",
      "test": "releases::tests::a_snapshot_that_fails_or_times_out_leaves_the_cut_whole",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-016",
      "requirement": "R-8",
      "test": "local_mode::a_cut_without_katalogr_ships_with_a_warning",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-016",
      "requirement": "R-9",
      "test": "releases::tests::a_stored_snapshot_holds_no_absolute_path_and_lists_its_repos",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-016",
      "requirement": "R-9",
      "test": "web::releases_page_names_the_snapshot_repos",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-016",
      "requirement": "R-10",
      "test": "katalogr::client::tests::the_shared_views_file_parses_as_a_view_answer",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-016",
      "requirement": "R-10",
      "test": "local_mode::kanbanr_works_with_no_katalogr_anywhere",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-016",
      "requirement": "R-11",
      "test": "katalogr::client::tests::an_absent_katalogr_is_detected_within_the_connect_budget",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-016",
      "requirement": "R-11",
      "test": "katalogr::docviews::tests::a_stored_view_costs_the_daemon_at_most_fifty_milliseconds",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-016",
      "requirement": "R-12",
      "test": "katalogr::tests::the_link_is_outside_the_stability_promise",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-016",
      "requirement": "R-13",
      "test": "web::doc_views_figure_is_a_section_with_position_and_source_under_it",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-030",
      "requirement": "R-1",
      "test": "run \"a_list_of_one_makes_one_deployment_and_one_sync_per_board\"... pass",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-030",
      "requirement": "R-1",
      "test": "run \"two_boards_make_two_clones_two_syncs_and_one_monitor\"... pass",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-030",
      "requirement": "R-1",
      "test": "deploy e2e: one site serves two boards' projects",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-030",
      "requirement": "R-1",
      "test": "deploy: the module, the example root and the e2e root validate under OpenTofu and Terraform",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-030",
      "requirement": "R-2",
      "test": "deploy/tests/test_sync_sh.py::test_clone_makes_a_full_checkout_owned_by_the_runner",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-030",
      "requirement": "R-2",
      "test": "deploy/tests/test_sync_sh.py::test_a_failed_clone_leaves_no_partial_checkout",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-030",
      "requirement": "R-2",
      "test": "deploy/tests/test_sync_sh.py::test_clone_twice_keeps_the_first_checkout",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-030",
      "requirement": "R-2",
      "test": "deploy/tests/test_sync_sh.py::test_clone_all_clones_each_board_and_stops_at_a_failure",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-030",
      "requirement": "R-3",
      "test": "deploy/tests/test_sync_sh.py::test_follow_fast_forwards_in_place",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-030",
      "requirement": "R-3",
      "test": "deploy/tests/test_sync_sh.py::test_follow_all_runs_one_loop_per_board",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-030",
      "requirement": "R-3",
      "test": "deploy e2e: a pushed board change shows on the page within one pull interval",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-030",
      "requirement": "R-3",
      "test": "deploy e2e: the page's live refresh fires for a pulled change",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-030",
      "requirement": "R-4",
      "test": "deploy/tests/test_sync_sh.py::test_follow_keeps_the_checkout_when_the_remote_is_not_a_fast_forward",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-030",
      "requirement": "R-4",
      "test": "deploy/tests/test_sync_sh.py::test_follow_backs_off_on_failed_fetches_and_recovers",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-030",
      "requirement": "R-4",
      "test": "deploy/tests/test_sync_sh.py::test_follow_reports_a_stalled_loop_to_its_probe",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-030",
      "requirement": "R-5",
      "test": "run \"the_monitor_is_non_root_read_only_and_probes_as_localhost\"... pass",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-030",
      "requirement": "R-5",
      "test": "store::tests::a_missing_index_on_a_read_only_board_is_built_in_memory",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-030",
      "requirement": "R-5",
      "test": "deploy e2e: the monitor serves its boards from a read-only mount as a non-root user",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-030",
      "requirement": "R-6",
      "test": "deploy e2e: the ingress host is answered and any other host is refused",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-030",
      "requirement": "R-7",
      "test": "run \"anonymous_boards_create_no_secret\"... pass",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-030",
      "requirement": "R-7",
      "test": "run \"a_token_makes_one_secret_mounted_only_for_its_board\"... pass",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-030",
      "requirement": "R-7",
      "test": "run \"an_ssh_remote_needs_a_key_and_known_hosts\"... pass",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-030",
      "requirement": "R-8",
      "test": "deploy/tests/test_check_tfvars.py::test_a_tracked_sensitive_tfvars_file_fails",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-030",
      "requirement": "R-8",
      "test": "deploy/tests/test_check_tfvars.py::test_a_tracked_state_file_fails",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-030",
      "requirement": "R-8",
      "test": "deploy/tests/test_check_tfvars.py::test_a_committed_tfvars_setting_a_sensitive_variable_fails",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-030",
      "requirement": "R-8",
      "test": "deploy/tests/test_check_tfvars.py::test_the_example_holds_only_placeholders",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-030",
      "requirement": "R-8",
      "test": "deploy/tests/test_check_tfvars.py::test_gitignore_covers_secrets_and_state",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-030",
      "requirement": "R-8",
      "test": "deploy/tests/test_check_tfvars.py::test_the_repository_passes",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-030",
      "requirement": "R-9",
      "test": "run \"the_network_policy_admits_only_the_ingress_controller\"... pass",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-030",
      "requirement": "R-10",
      "test": "compose: mode (a), remote URLs, validates",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-030",
      "requirement": "R-10",
      "test": "compose: mode (b), local board folders, validates",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-030",
      "requirement": "R-10",
      "test": "compose: mode (b) serves a local board read-only and reports healthy",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-030",
      "requirement": "R-10",
      "test": "deploy/tests/test_serve_sh.py::test_one_board_passes_one_board_flag",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-030",
      "requirement": "R-10",
      "test": "deploy/tests/test_serve_sh.py::test_several_boards_pass_one_board_flag_each",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-030",
      "requirement": "R-10",
      "test": "deploy/tests/test_serve_sh.py::test_a_folder_without_projects_is_refused",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-030",
      "requirement": "R-12",
      "test": "deploy e2e: a pushed board change shows on the page within one pull interval",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-030",
      "requirement": "R-13",
      "test": "run \"a_named_pull_secret_is_given_to_the_pod\"... pass",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-030",
      "requirement": "R-13",
      "test": "run \"no_pull_secret_is_named_by_default\"... pass",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-033",
      "requirement": "R-1",
      "test": "profile::tests::ask_lists_the_setup_areas_the_folder_does_not_answer_recommended_first_in_dialogs_of_four",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-033",
      "requirement": "R-1",
      "test": "local_mode::profile_ask_json_prefills_detected_answers_and_changes_nothing",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-033",
      "requirement": "R-1",
      "test": "project::tests::setup_questions_name_the_baseline_after_the_charter",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-033",
      "requirement": "R-1",
      "test": "profile::tests::ask_explains_an_area_with_why_fits_when_and_costs",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-033",
      "requirement": "R-1",
      "test": "profile::tests::a_built_in_option_without_reasoning_is_refused",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-033",
      "requirement": "R-1",
      "test": "local_mode::setup_proposes_packs_from_the_facts",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-033",
      "requirement": "R-2",
      "test": "readiness::tests::design_review_is_held_while_the_design_touches_an_area_the_baseline_has_not_answered",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-033",
      "requirement": "R-2",
      "test": "baseline::tests::an_answered_area_is_never_asked_again_and_a_deferred_one_is_asked_at_the_next_design_that_touches_it",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-033",
      "requirement": "R-3",
      "test": "baseline::tests::an_answer_becomes_a_proposed_revision_in_effect_only_once_the_person_accepts_it",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-033",
      "requirement": "R-3",
      "test": "local_mode::baseline_accept_from_a_claude_session_is_refused_by_core",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-033",
      "requirement": "R-3",
      "test": "baseline::tests::accepting_a_revision_writes_each_constraints_adr_and_supersedes_what_it_replaces",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-033",
      "requirement": "R-3",
      "test": "web::baseline_page_shows_areas_and_accepts_a_revision",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-033",
      "requirement": "R-3",
      "test": "baseline::tests::an_accepted_entry_with_a_release_gate_requires_it_at_the_stage",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-033",
      "requirement": "R-3",
      "test": "baseline::tests::withdrawing_the_entry_removes_the_stage_requirement_it_added",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-033",
      "requirement": "R-3",
      "test": "local_mode::promote_is_refused_until_the_baselines_gate_has_passed",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-033",
      "requirement": "R-3",
      "test": "decisions::tests::accepting_a_baseline_revision_is_the_persons_in_every_mode",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-033",
      "requirement": "R-3",
      "test": "local_mode::release_stages_show_the_baselines_stage_gate",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-033",
      "requirement": "R-3",
      "test": "local_mode::check_names_a_baseline_gate_nothing_records_yet",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-033",
      "requirement": "R-3",
      "test": "web::baseline",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-033",
      "requirement": "R-4",
      "test": "readiness::tests::a_design_touching_a_baseline_entry_without_naming_it_is_not_ready",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-033",
      "requirement": "R-4",
      "test": "readiness::tests::a_design_that_names_another_option_of_an_answered_area_is_flagged_at_design_review",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-033",
      "requirement": "R-4",
      "test": "baseline::tests::the_baseline_section_names_entries_with_a_test_or_a_reason",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-033",
      "requirement": "R-4",
      "test": "profile::tests::touches_matches_file_tokens_by_path_boundary_and_words_whole",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-033",
      "requirement": "R-5",
      "test": "local_mode::profile_update_is_reported_and_adopted_only_on_request_with_answers_kept",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-033",
      "requirement": "R-5",
      "test": "doctor::tests::doctor_reports_a_newer_profile_and_its_new_areas",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-033",
      "requirement": "R-5",
      "test": "profile::tests::a_profile_name_resolves_board_then_personal_then_builtin_and_save_versions_a_change",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-033",
      "requirement": "R-5",
      "test": "profile::tests::the_starter_profile_checks_clean_and_validation_names_each_problem",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-033",
      "requirement": "R-5",
      "test": "profile::tests::packs_compose_with_unique_area_names",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-033",
      "requirement": "R-5",
      "test": "profile::tests::a_removed_pack_keeps_its_entries_and_stops_asking",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-033",
      "requirement": "R-5",
      "test": "doctor::tests::a_stage_edited_away_from_the_baseline_is_reported",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-033",
      "requirement": "R-6",
      "test": "web::baseline_page_sits_under_the_architecture_area",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-035",
      "requirement": "R-1",
      "test": "passes::tests::an_approving_answer_makes_a_matching_one_time_pass",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-035",
      "requirement": "R-1",
      "test": "passes::tests::a_tag_is_read_by_its_tokens_and_nothing_else",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-035",
      "requirement": "R-1",
      "test": "hooks::tests::install_registers_the_ask_user_question_hook",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-035",
      "requirement": "R-1",
      "test": "local_mode::decisions_heard_makes_a_pass_and_the_verdict_uses_it_once",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-035",
      "requirement": "R-2",
      "test": "decisions::tests::a_conversation_verdict_needs_a_matching_pass_and_keeps_the_question_and_answer",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-035",
      "requirement": "R-2",
      "test": "decisions::tests::leaving_conversation_mode_drops_every_pass",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-035",
      "requirement": "R-2",
      "test": "models::tests::the_question_and_answer_survive_an_older_reader",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-035",
      "requirement": "R-2",
      "test": "tests::the_guard_refuses_claude_making_a_pass",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-cli/src/main.rs"
      ]
    },
    {
      "code": "FTR-035",
      "requirement": "R-2",
      "test": "tests::the_docs_guard_refuses_writing_a_pass",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-cli/src/main.rs"
      ]
    },
    {
      "code": "FTR-035",
      "requirement": "R-2",
      "test": "local_mode::decisions_question_prints_the_tagged_question_only_in_conversation_mode",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-035",
      "requirement": "R-2",
      "test": "skill::tests::skill_asks_for_a_verdict_only_in_conversation_mode_with_the_boards_question",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-035",
      "requirement": "R-2",
      "test": "hooks::tests::status_warns_of_a_pre_tool_use_hook_on_ask_user_question_but_not_the_walkthroughs",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-035",
      "requirement": "R-2",
      "test": "local_mode::decisions_heard_makes_a_pass_and_the_verdict_uses_it_once",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-038",
      "requirement": "R-1",
      "test": "reviewgroups::tests::waiting_decisions_are_grouped_by_the_decision_they_need",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-038",
      "requirement": "R-1",
      "test": "review_groups::the_summary_counts_each_group_and_hides_the_empty_ones",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-038",
      "requirement": "R-1",
      "test": "web::check_review_tabs_carry_counts_and_open_the_largest_group",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-038",
      "requirement": "R-2",
      "test": "web::check_review_selection_stays_within_one_group",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-038",
      "requirement": "R-2",
      "test": "web::check_review_undecidable_row_says_why_and_cannot_be_selected",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-038",
      "requirement": "R-2",
      "test": "reviewgroups::tests::a_manual_check_not_yet_due_is_not_counted_in_its_group",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-038",
      "requirement": "R-2",
      "test": "web::check_review_select_all_ticks_and_unticks_without_error",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-038",
      "requirement": "R-2",
      "test": "web::check_group_action_takes_only_the_rows_shown",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-038",
      "requirement": "R-2",
      "test": "web::check_review_select_all_shows_part_selection_and_the_count",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-038",
      "requirement": "R-3",
      "test": "write::tests::a_group_decision_records_one_verdict_per_item_in_one_commit",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-038",
      "requirement": "R-3",
      "test": "review_groups::a_group_decision_from_the_monitor_records_each_verdict_as_the_person",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-038",
      "requirement": "R-3",
      "test": "web::check_review_group_action_asks_first_naming_the_items",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-038",
      "requirement": "R-3",
      "test": "reviewgroups::tests::a_row_the_page_blocks_on_drift_is_refused_by_the_decision",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-038",
      "requirement": "R-4",
      "test": "review_groups::a_group_decision_that_mixes_decisions_or_comes_from_claude_is_refused",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-038",
      "requirement": "R-4",
      "test": "origin::tests::a_group_decision_is_a_verdict_refused_to_claude",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-038",
      "requirement": "R-5",
      "test": "web::check_review_batch_selection_confirms_the_batch_after_asking",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-038",
      "requirement": "R-5",
      "test": "web::check_review_prepared_rows_arrive_unselected",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-038",
      "requirement": "R-5",
      "test": "web::check_review_batch_is_selected_by_its_own_button",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-038",
      "requirement": "R-6",
      "test": "web::check_review_url_names_the_group_and_open_rows",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-038",
      "requirement": "R-7",
      "test": "review_groups::a_rows_evidence_is_read_alone",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-038",
      "requirement": "R-8",
      "test": "review_groups::the_summary_and_a_group_slice_meet_their_budgets",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-038",
      "requirement": "R-9",
      "test": "web::check_review_rows_are_single_line_and_the_action_bar_is_sticky",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-038",
      "requirement": "R-9",
      "test": "web::check_row_arrow_sits_beside_the_title",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-038",
      "requirement": "R-9",
      "test": "web::check_manual_check_rows_fit_the_page_with_their_arrow",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-038",
      "requirement": "R-9",
      "test": "web::check_manual_item_arrow_sits_beside_its_heading",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-038",
      "requirement": "R-9",
      "test": "web::check_review_row_columns_hold_their_place",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-038",
      "requirement": "R-9",
      "test": "web::check_review_rows_fit_a_390_px_screen",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-038",
      "requirement": "R-10",
      "test": "web::check_review_rows_are_headed",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-038",
      "requirement": "R-11",
      "test": "web::check_review_reasoned_actions_stay_in_the_row",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-039",
      "requirement": "R-1",
      "test": "judgement::tests::a_second_manual_test_is_refused",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-039",
      "requirement": "R-1",
      "test": "judgement::tests::an_item_that_already_had_two_keeps_them_until_one_is_added_or_renamed",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-039",
      "requirement": "R-1",
      "test": "local_mode::feature_define_refuses_a_second_manual_test",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-039",
      "requirement": "R-2",
      "test": "judgement::tests::observable_wording_is_refused_with_the_kind_to_use",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-039",
      "requirement": "R-2",
      "test": "judgement::tests::a_manual_test_must_say_what_the_person_judges",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-039",
      "requirement": "R-2",
      "test": "judgement::tests::a_test_that_says_what_a_person_judges_is_accepted",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-039",
      "requirement": "R-3",
      "test": "readiness::tests::a_judgement_test_never_holds_an_items_gate",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-039",
      "requirement": "R-3",
      "test": "local_mode::finish_completes_an_item_whose_only_open_test_is_a_judgement_test",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-039",
      "requirement": "R-4",
      "test": "releases::tests::an_open_judgement_test_is_asked_at_the_cut",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-039",
      "requirement": "R-5",
      "test": "models::tests::a_change_to_tests_only_is_told_apart",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-039",
      "requirement": "R-5",
      "test": "review::tests::a_tests_only_change_is_marked_on_its_review_entry",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-039",
      "requirement": "R-5",
      "test": "store::tests::approving_a_tests_only_change_records_its_scope",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-039",
      "requirement": "R-6",
      "test": "judgement::tests::findings_name_an_item_with_two_manual_tests_or_observable_wording",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-039",
      "requirement": "R-6",
      "test": "doctor::tests::doctor_reports_manual_tests_that_break_the_judgement_rule",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-039",
      "requirement": "R-7",
      "test": "models::tests::no_definition_template_offers_a_manual_test",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-040",
      "requirement": "R-1",
      "test": "boards::tests::open_lists_each_boards_projects_in_list_order",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-040",
      "requirement": "R-1",
      "test": "several_boards::one_server_lists_both_boards_projects",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-040",
      "requirement": "R-1",
      "test": "several_boards::a_project_route_answers_from_its_own_board",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-040",
      "requirement": "R-2",
      "test": "view_daemon::serve_with_board_refuses_allow_writes",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-040",
      "requirement": "R-2",
      "test": "several_boards::write_routes_are_absent_with_boards",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-040",
      "requirement": "R-2",
      "test": "several_boards::no_board_folder_changes_while_served",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-040",
      "requirement": "R-3",
      "test": "boards::tests::a_folder_without_projects_is_refused",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-040",
      "requirement": "R-3",
      "test": "boards::tests::two_boards_with_one_name_are_refused",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-040",
      "requirement": "R-3",
      "test": "boards::tests::a_project_on_two_boards_is_refused_naming_both",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-040",
      "requirement": "R-3",
      "test": "view_daemon::serve_with_board_and_data_dir_is_refused",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-040",
      "requirement": "R-4",
      "test": "boards::tests::each_boards_store_reads_its_own_folder",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-040",
      "requirement": "R-4",
      "test": "several_boards::each_projects_activity_comes_from_its_own_board",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-040",
      "requirement": "R-5",
      "test": "several_boards::a_dependency_on_another_boards_project_is_not_resolved",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-040",
      "requirement": "R-5",
      "test": "web::check_feature_page_marks_a_dependency_on_another_board_external",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-040",
      "requirement": "R-6",
      "test": "several_boards::a_change_on_the_second_board_fires_its_projects_event",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-040",
      "requirement": "R-7",
      "test": "boards::tests::a_project_added_later_to_a_second_board_is_served_from_the_first",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-040",
      "requirement": "R-7",
      "test": "several_boards::the_board_list_reports_a_later_conflict",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-040",
      "requirement": "R-8",
      "test": "several_boards::the_board_list_names_each_boards_projects_and_last_commit",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-040",
      "requirement": "R-8",
      "test": "boards::tests::a_board_that_is_not_a_repository_is_served_and_says_why_it_has_no_history",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-040",
      "requirement": "R-8",
      "test": "server::contract_matches_openapi",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-server/tests/contract.rs"
      ]
    },
    {
      "code": "FTR-040",
      "requirement": "R-9",
      "test": "web::check_home_groups_projects_by_board",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-040",
      "requirement": "R-10",
      "test": "several_boards::a_list_of_one_board_serves_as_the_data_folder_did",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-040",
      "requirement": "R-10",
      "test": "view_daemon::view_daemon_serves_local_data_without_auth",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-040",
      "requirement": "R-11",
      "test": "several_boards::a_global_read_answers_the_first_board_unless_one_is_named",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-041",
      "requirement": "R-1",
      "test": "releases::tests::releases_fall_into_current_planned_and_past",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-041",
      "requirement": "R-1",
      "test": "view_daemon::the_releases_summary_counts_each_tab",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-041",
      "requirement": "R-1",
      "test": "web::check_releases_tabs_carry_counts_and_open_current_first",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-041",
      "requirement": "R-2",
      "test": "view_daemon::a_releases_tab_lists_only_its_releases_newest_first",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-041",
      "requirement": "R-2",
      "test": "web::check_releases_first_release_is_open_unless_the_url_names_others",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-041",
      "requirement": "R-3",
      "test": "web::check_release_header_carries_chips_stepper_and_next_step",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-041",
      "requirement": "R-3",
      "test": "web::check_release_blocking_reason_is_shown_once",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-041",
      "requirement": "R-4",
      "test": "releases::tests::a_release_item_table_lists_its_items_with_tests_and_signoffs",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-041",
      "requirement": "R-4",
      "test": "view_daemon::a_release_items_route_returns_only_that_release",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-041",
      "requirement": "R-4",
      "test": "web::check_release_item_table_sorts_filters_and_narrows",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-041",
      "requirement": "R-5",
      "test": "web::check_releases_url_names_the_tab_and_open_releases",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-041",
      "requirement": "R-6",
      "test": "web::check_releases_page_reads_only_what_is_open",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-041",
      "requirement": "R-7",
      "test": "view_daemon::the_releases_summary_and_a_tab_slice_meet_their_budgets",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-041",
      "requirement": "R-8",
      "test": "web::check_release_header_is_two_lines_with_a_dot_stepper",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-041",
      "requirement": "R-9",
      "test": "web::check_releases_read_plans_only_for_current_and_open_releases",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-041",
      "requirement": "R-10",
      "test": "web::check_releases_filter_reads_no_closed_table",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-041",
      "requirement": "R-10",
      "test": "web::check_releases_filter_wears_the_kit_search_style",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-043",
      "requirement": "R-1",
      "test": "planview::tests::rows_fall_into_current_planned_and_past",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-043",
      "requirement": "R-1",
      "test": "view_daemon::the_plan_summary_counts_each_tab",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-043",
      "requirement": "R-1",
      "test": "web::check_plan_tabs_carry_counts_and_open_current_when_work_runs",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-043",
      "requirement": "R-2",
      "test": "planview::tests::the_current_window_centres_on_today_and_covers_the_running_sprint",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-043",
      "requirement": "R-3",
      "test": "planview::tests::an_item_is_placed_by_its_sprint_its_moves_or_its_start_and_never_at_a_made_up_date",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-043",
      "requirement": "R-3",
      "test": "planview::tests::a_rows_items_mark_the_critical_path",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-043",
      "requirement": "R-4",
      "test": "planview::tests::planned_rows_are_soonest_first_and_milestones_carry_their_items_by_status",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-043",
      "requirement": "R-5",
      "test": "planview::tests::past_rows_are_newest_first_with_planned_delivered_and_carried",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-043",
      "requirement": "R-6",
      "test": "web::check_plan_replaces_the_gantt_and_schedule_pages",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-043",
      "requirement": "R-6",
      "test": "web::check_plan_url_names_the_tab_and_open_rows",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-043",
      "requirement": "R-7",
      "test": "planview::tests::the_portfolio_timeline_has_one_row_per_project",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-043",
      "requirement": "R-7",
      "test": "web::check_portfolio_timeline_has_one_row_per_project",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-043",
      "requirement": "R-8",
      "test": "web::check_plan_page_reads_only_what_is_open",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-043",
      "requirement": "R-9",
      "test": "view_daemon::the_plan_summary_and_a_tab_slice_meet_their_budgets",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-043",
      "requirement": "R-10",
      "test": "web::check_plan_timeline_draws_tall_bands_with_progress_a_release_lane_and_a_today_line",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-045",
      "requirement": "R-1",
      "test": "background::tests::a_burst_of_triggers_runs_drift_once_more_after_the_current_run",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-045",
      "requirement": "R-1",
      "test": "background::tests::a_code_head_change_triggers_a_run",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-045",
      "requirement": "R-1",
      "test": "background::tests::a_slices_event_for_the_project_triggers_a_run",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-045",
      "requirement": "R-1",
      "test": "background::tests::a_pass_triggers_no_second_pass_through_its_own_drift_event",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-045",
      "requirement": "R-2",
      "test": "background::tests::the_latest_result_carries_its_revisions_and_time",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-045",
      "requirement": "R-2",
      "test": "monitor_reads::drift_latest_answers_from_the_last_run_without_computing",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-045",
      "requirement": "R-2",
      "test": "memo::tests::drift_latest_is_never_memoised",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-045",
      "requirement": "R-2",
      "test": "background::tests::a_finished_run_sends_a_drift_slices_event",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-045",
      "requirement": "R-3",
      "test": "background::tests::a_run_in_progress_is_reported_beside_the_last_result",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-045",
      "requirement": "R-3",
      "test": "background::tests::before_the_first_run_finishes_the_state_is_computing",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-045",
      "requirement": "R-4",
      "test": "background::tests::without_a_code_repository_drift_is_unavailable_and_never_runs",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-045",
      "requirement": "R-5",
      "test": "background::tests::a_failed_run_keeps_the_last_result_and_names_the_error",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-045",
      "requirement": "R-6",
      "test": "background::tests::a_run_writes_nothing_to_the_board",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-045",
      "requirement": "R-7",
      "test": "background::tests::a_pass_warms_the_summary_routes_before_drift",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-045",
      "requirement": "R-8",
      "test": "web::check_drift_age_label",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-045",
      "requirement": "R-9",
      "test": "routes::tests::drift_latest_loads_no_board",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-045",
      "requirement": "R-10",
      "test": "background::tests::a_new_worker_starts_computing_and_reads_no_earlier_result",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-046",
      "requirement": "R-1",
      "test": "web::check_tabs_pick_requested_then_preferred_then_largest",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-046",
      "requirement": "R-1",
      "test": "web::check_tabs_markup_is_a_tablist_with_counts",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-046",
      "requirement": "R-2",
      "test": "web::check_accordion_body_renders_only_when_open",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-046",
      "requirement": "R-2",
      "test": "web::check_accordion_header_is_a_heading_with_aria_expanded",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-046",
      "requirement": "R-3",
      "test": "web::check_table_sorts_stably_with_nulls_last",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-046",
      "requirement": "R-3",
      "test": "web::check_table_filter_matches_every_token",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-046",
      "requirement": "R-3",
      "test": "web::check_table_csv_quotes_and_neutralises_formulas",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-046",
      "requirement": "R-3",
      "test": "web::check_table_markup_has_caption_and_sort_state",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-046",
      "requirement": "R-4",
      "test": "web::check_progress_percentages_sum_to_100",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-046",
      "requirement": "R-4",
      "test": "web::check_pills_and_tiles_carry_text_not_colour_alone",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-046",
      "requirement": "R-5",
      "test": "web::check_matrix_cells_link_to_their_lists",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-046",
      "requirement": "R-5",
      "test": "web::check_timeline_scales_and_clamps_to_its_window",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-046",
      "requirement": "R-5",
      "test": "web::check_stepper_marks_done_current_and_next",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-046",
      "requirement": "R-6",
      "test": "web::check_states_are_distinct_and_empty_offers_a_sentence",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-046",
      "requirement": "R-7",
      "test": "web::check_ui_uses_tokens_only",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-046",
      "requirement": "R-8",
      "test": "web::check_gallery_shows_every_exported_component",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-046",
      "requirement": "R-9",
      "test": "web::check_type_scale_is_the_chosen_five_steps",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-046",
      "requirement": "R-10",
      "test": "web::check_severity_palette_is_the_chosen_values",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-046",
      "requirement": "R-11",
      "test": "web::check_pages_and_markdown_are_uncapped_and_rows_at_36px",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-046",
      "requirement": "R-12",
      "test": "web::check_tabs_are_underlined_with_an_accent_bar",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-047",
      "requirement": "R-1",
      "test": "web::check_nav_lists_every_page_route_once",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-047",
      "requirement": "R-1",
      "test": "web::check_nav_hides_releases_without_cadence_and_empty_areas",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-047",
      "requirement": "R-2",
      "test": "web::check_nav_marks_the_active_area",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-047",
      "requirement": "R-3",
      "test": "web::check_nav_menus_open_one_at_a_time_and_close_on_escape",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-047",
      "requirement": "R-3",
      "test": "web::check_nav_menus_are_disclosure_buttons",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-047",
      "requirement": "R-4",
      "test": "web::check_nav_collapses_behind_one_button_at_the_narrow_breakpoint",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-047",
      "requirement": "R-4",
      "test": "web::check_narrow_top_bar_keeps_its_controls_on_one_row",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-047",
      "requirement": "R-4",
      "test": "web::check_narrow_pages_keep_wide_content_in_its_own_frame",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-047",
      "requirement": "R-5",
      "test": "web::check_shell_links_are_not_duplicated",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-047",
      "requirement": "R-6",
      "test": "web::check_nav_areas_with_several_pages_are_menu_buttons",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-047",
      "requirement": "R-7",
      "test": "web::check_nav_puts_review_second_under_work",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-047",
      "requirement": "R-8",
      "test": "web::check_nav_renders_a_one_page_area_as_a_link_named_for_the_area",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-048",
      "requirement": "R-1",
      "test": "attention::tests::lines_cover_every_waiting_kind_with_counts_and_links",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-048",
      "requirement": "R-1",
      "test": "attention::tests::an_empty_board_needs_nothing",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-048",
      "requirement": "R-2",
      "test": "attention::tests::the_badge_counts_only_the_persons_decisions",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-048",
      "requirement": "R-2",
      "test": "monitor_reads::attention_counts_match_the_review_groups",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-048",
      "requirement": "R-3",
      "test": "web::check_needs_you_badge_and_drawer",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-048",
      "requirement": "R-4",
      "test": "web::check_project_root_is_the_overview_and_the_board_moved",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-048",
      "requirement": "R-5",
      "test": "overview::tests::now_shows_the_running_sprint_the_release_in_flight_and_open_milestones",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-048",
      "requirement": "R-5",
      "test": "overview::tests::with_no_sprint_or_release_now_is_empty_not_an_error",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-048",
      "requirement": "R-5",
      "test": "web::check_overview_milestones_are_named",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-048",
      "requirement": "R-6",
      "test": "overview::tests::the_board_holds_counts_match_the_report",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-048",
      "requirement": "R-6",
      "test": "overview::tests::items_by_kind_count_untyped_apart",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-048",
      "requirement": "R-7",
      "test": "overview::tests::goals_count_items_done_open_and_requirements_proven",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-048",
      "requirement": "R-8",
      "test": "overview::tests::recent_lists_adrs_verdicts_and_releases_newest_first_in_words",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-048",
      "requirement": "R-8",
      "test": "activity::tests::a_message_reads_as_the_item_and_what_happened",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-048",
      "requirement": "R-8",
      "test": "web::check_timeline_marks_on_one_day_draw_as_one_mark",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-048",
      "requirement": "R-9",
      "test": "web::check_overview_numbers_all_link",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-048",
      "requirement": "R-9",
      "test": "items::tests::filters_by_kind_status_goal_and_evidence",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-048",
      "requirement": "R-9",
      "test": "items::tests::evidence_uses_the_reports_rule",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-048",
      "requirement": "R-9",
      "test": "web::check_items_page_reads_its_filters_from_the_url",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-048",
      "requirement": "R-9",
      "test": "web::check_items_codes_do_not_wrap",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-048",
      "requirement": "R-10",
      "test": "web::check_overview_empty_states_ask_claude",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-048",
      "requirement": "R-11",
      "test": "monitor_reads::overview_and_attention_stay_small",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-048",
      "requirement": "R-12",
      "test": "web::check_home_redirects_to_the_only_project",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-048",
      "requirement": "R-13",
      "test": "web::check_flow_tiles_offer_the_flow_report_sentence",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-049",
      "requirement": "R-1",
      "test": "planning::tests::a_planning_decision_is_kept_as_a_file_and_changes_no_plan",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-049",
      "requirement": "R-1",
      "test": "planning::a_planning_decision_from_the_monitor_is_recorded_as_the_person_in_one_commit",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-049",
      "requirement": "R-1",
      "test": "web::check_planning_action_asks_first_and_posts_one_decision",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-049",
      "requirement": "R-2",
      "test": "origin::tests::a_planning_decision_is_refused_to_claude",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-049",
      "requirement": "R-2",
      "test": "planning::claude_cannot_record_a_planning_decision",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-049",
      "requirement": "R-3",
      "test": "planning::tests::pending_lists_decisions_with_no_outcome",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-049",
      "requirement": "R-3",
      "test": "local_mode::board_lists_pending_planning_decisions",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-049",
      "requirement": "R-3",
      "test": "web::check_plan_rows_show_pending_planning_decisions",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-049",
      "requirement": "R-3",
      "test": "attention::tests::pending_planning_decisions_are_listed_but_not_counted",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-049",
      "requirement": "R-4",
      "test": "planning::tests::carrying_out_records_the_outcome_with_the_change",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-049",
      "requirement": "R-4",
      "test": "local_mode::sprint_plan_with_a_decision_carries_it_out",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-049",
      "requirement": "R-4",
      "test": "local_mode::a_plan_command_that_does_not_match_its_decision_is_refused",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-049",
      "requirement": "R-5",
      "test": "planning::tests::a_decline_keeps_its_reason_and_nearest_move",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-049",
      "requirement": "R-5",
      "test": "web::check_a_declined_planning_decision_offers_the_nearest_move",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-049",
      "requirement": "R-6",
      "test": "planning::tests::assess_names_frozen_scope_dependencies_and_dates",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-049",
      "requirement": "R-7",
      "test": "web::check_plan_drag_drafts_a_request_and_moves_nothing",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-049",
      "requirement": "R-8",
      "test": "skill::tests::skill_says_claude_carries_out_planning_decisions_and_never_records_one",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-049",
      "requirement": "R-9",
      "test": "local_mode::the_person_may_carry_out_their_own_planning_decision",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-055",
      "requirement": "R-1",
      "test": "local_mode::every_prepare_command_takes_a_batch",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-055",
      "requirement": "R-2",
      "test": "prepared::tests::a_batch_of_ratifications_is_confirmed_in_one_action",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-055",
      "requirement": "R-3",
      "test": "local_mode::every_prepare_command_takes_a_batch",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-056",
      "requirement": "R-1",
      "test": "store::tests::a_renamed_item_keeps_its_old_code_as_an_alias",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-056",
      "requirement": "R-1",
      "test": "store::tests::a_rename_rewrites_dependencies_on_the_old_code_across_the_board",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-056",
      "requirement": "R-1",
      "test": "store::tests::renaming_back_to_an_earlier_code_keeps_every_code",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-056",
      "requirement": "R-2",
      "test": "aliases::tests::an_alias_resolves_to_the_item_that_carries_it",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-056",
      "requirement": "R-2",
      "test": "local_mode::feature_show_answers_an_old_code_with_the_renamed_item",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-056",
      "requirement": "R-2",
      "test": "local_mode::why_traces_a_commit_trailer_naming_an_old_code",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-056",
      "requirement": "R-2",
      "test": "refs::tests::a_link_to_an_old_code_resolves_and_points_at_the_new_code",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-056",
      "requirement": "R-2",
      "test": "docdrift::tests::item_changes_finds_commits_that_name_an_earlier_code",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-056",
      "requirement": "R-2",
      "test": "tests::an_earlier_code_in_the_scope_still_records_the_items_tests",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-cli/src/main.rs"
      ]
    },
    {
      "code": "FTR-056",
      "requirement": "R-2",
      "test": "agentscope::tests::commit_verdict_accepts_an_earlier_code_of_the_scoped_item",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-056",
      "requirement": "R-2",
      "test": "retro::tests::a_sprint_retro_finds_a_carried_item_under_its_earlier_code",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-056",
      "requirement": "R-2",
      "test": "coderepo::tests::merge_commit_for_finds_a_merge_under_an_earlier_code",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-056",
      "requirement": "R-2",
      "test": "reviewgroups::tests::a_manual_row_keyed_by_an_earlier_code_still_finds_its_evidence",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-056",
      "requirement": "R-2",
      "test": "scm::tests::a_branch_under_an_earlier_code_names_the_item",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-056",
      "requirement": "R-2",
      "test": "sprints::tests::an_earlier_code_still_finds_an_item_outside_the_running_sprint",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-056",
      "requirement": "R-2",
      "test": "sprints::tests::an_earlier_code_still_finds_the_item_a_sprint_carried_out",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-056",
      "requirement": "R-2",
      "test": "timings::tests::an_earlier_code_still_finds_the_run_rows_of_the_item",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-056",
      "requirement": "R-2",
      "test": "trace::tests::a_doc_naming_an_earlier_code_traces_to_the_item",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-056",
      "requirement": "R-3",
      "test": "web::check_feature_page_redirects_an_earlier_code",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-056",
      "requirement": "R-4",
      "test": "store::tests::a_rename_keeps_the_items_approval_and_sign_offs_current",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-056",
      "requirement": "R-4",
      "test": "store::tests::a_sign_off_pin_kept_under_an_earlier_code_is_found",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-056",
      "requirement": "R-4",
      "test": "aliases::tests::records_naming_an_earlier_code_count_for_the_item",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-056",
      "requirement": "R-5",
      "test": "store::tests::an_earlier_code_is_never_given_to_a_new_item",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-056",
      "requirement": "R-5",
      "test": "store::tests::the_counter_skips_numbers_held_as_aliases",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-056",
      "requirement": "R-5",
      "test": "store::tests::renaming_to_another_items_earlier_code_is_refused",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-056",
      "requirement": "R-6",
      "test": "aliases::tests::the_recode_plan_gives_each_mismatched_item_its_kinds_next_code",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-056",
      "requirement": "R-6",
      "test": "aliases::tests::the_recode_plan_is_empty_when_every_code_fits",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-056",
      "requirement": "R-6",
      "test": "local_mode::feature_recode_prints_the_plan_and_writes_nothing",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-056",
      "requirement": "R-7",
      "test": "store::tests::applying_a_recode_plan_renames_every_item_in_one_write",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-056",
      "requirement": "R-7",
      "test": "store::tests::a_stale_recode_plan_is_refused_and_changes_nothing",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-056",
      "requirement": "R-7",
      "test": "write::tests::claude_cannot_apply_a_recode_plan",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-056",
      "requirement": "R-7",
      "test": "prepared::tests::confirming_a_recode_plan_applies_it_as_the_person",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-056",
      "requirement": "R-7",
      "test": "local_mode::feature_recode_apply_makes_one_board_commit",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-056",
      "requirement": "R-7",
      "test": "web::check_review_page_shows_a_recode_plan_to_confirm",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-056",
      "requirement": "R-7",
      "test": "reviewgroups::tests::a_prepared_recode_plan_is_its_own_group",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-056",
      "requirement": "R-8",
      "test": "aliases::tests::the_contract_example_resolves_as_documented",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-056",
      "requirement": "R-9",
      "test": "doctor::tests::an_alias_that_breaks_one_code_one_item_is_reported",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-056",
      "requirement": "R-10",
      "test": "aliases::tests::an_aliased_board_needs_no_new_schema_version",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-056",
      "requirement": "R-11",
      "test": "web::check_review_page_shows_a_recode_plan_to_confirm",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-057",
      "requirement": "R-1",
      "test": "web::check_manual_checks_group_under_their_item",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-057",
      "requirement": "R-2",
      "test": "web::check_manual_checks_put_the_release_being_shipped_first",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-057",
      "requirement": "R-3",
      "test": "releases::tests::the_tests_a_promotion_waits_for_are_the_same_for_the_plan_and_the_manual_list",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-057",
      "requirement": "R-3",
      "test": "web::check_manual_checks_mark_a_check_that_blocks_promote",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-057",
      "requirement": "R-4",
      "test": "web::check_manual_item_group_confirms_its_prepared_results_together",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-058",
      "requirement": "R-1",
      "test": "evidence::tests::nextest_output_is_read_as_the_boards_test_names",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-058",
      "requirement": "R-1",
      "test": "evidence::tests::nextest_lines_keep_their_durations",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-058",
      "requirement": "R-2",
      "test": "evidence::tests::vitest_and_playwright_lines_keep_their_durations",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-058",
      "requirement": "R-3",
      "test": "evidence::tests::cargo_test_integration_output_is_read_as_the_boards_test_names",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-058",
      "requirement": "R-4",
      "test": "timings::tests::a_run_file_is_written_once_and_read_back",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-058",
      "requirement": "R-4",
      "test": "store::tests::a_timed_result_is_kept_in_a_run_file_and_an_unchanged_state_leaves_the_item_alone",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-058",
      "requirement": "R-4",
      "test": "local_mode::capture_records_results_from_a_nextest_run",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-058",
      "requirement": "R-5",
      "test": "evidence::tests::a_run_without_durations_records_results_and_no_timing",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-058",
      "requirement": "R-5",
      "test": "local_mode::a_cargo_test_run_records_results_and_keeps_no_timing",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-058",
      "requirement": "R-6",
      "test": "tests::an_agents_capture_keeps_only_its_own_items_durations",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-cli/src/main.rs"
      ]
    },
    {
      "code": "FTR-058",
      "requirement": "R-7",
      "test": "evidence::tests::a_nextest_junit_report_is_read_with_names_results_and_durations",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-058",
      "requirement": "R-7",
      "test": "local_mode::capture_reads_a_junit_report_into_results_and_durations",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-058",
      "requirement": "R-8",
      "test": "timings::tests::the_last_duration_is_the_newest_kept_one",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-058",
      "requirement": "R-8",
      "test": "local_mode::feature_show_and_check_name_the_last_durations",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-058",
      "requirement": "R-8",
      "test": "web::check_item_page_shows_a_tests_last_duration",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-058",
      "requirement": "R-9",
      "test": "timings::tests::the_report_ranks_slowest_and_slowing_from_kept_runs_only",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-058",
      "requirement": "R-9",
      "test": "timings::tests::with_no_shipped_release_the_report_says_there_is_no_baseline",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-058",
      "requirement": "R-9",
      "test": "view_daemon::the_timings_routes_answer_last_durations_and_the_report",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-058",
      "requirement": "R-10",
      "test": "test_ci_local.KeptRuns.test_a_clean_run_captures_its_kept_report_at_head",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-058",
      "requirement": "R-10",
      "test": "test_ci_local.ScopedWrites.test_a_capture_record_with_a_timings_file_passes",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-058",
      "requirement": "R-11",
      "test": "timings::tests::reads_stay_within_budget_on_500_runs",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-058",
      "requirement": "R-12",
      "test": "evidence::tests::a_junit_report_with_a_doctype_or_entity_is_refused",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-059",
      "requirement": "R-1",
      "test": "hookhealth::tests::a_replaced_missing_or_redirected_git_hook_is_named_with_its_fix",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-059",
      "requirement": "R-1",
      "test": "local_mode::doctor_git_status_and_recover_name_a_hook_another_tool_replaced",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-059",
      "requirement": "R-2",
      "test": "scm::tests::a_chained_hook_runs_first_and_its_failure_fails_the_commit",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-059",
      "requirement": "R-3",
      "test": "shellwrap::tests::known_wrappers_are_set_aside_by_whole_word",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-059",
      "requirement": "R-3",
      "test": "tests::the_guard_judges_a_wrapped_command_as_the_bare_one",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-cli/src/main.rs"
      ]
    },
    {
      "code": "FTR-059",
      "requirement": "R-3",
      "test": "local_mode::a_wrapped_commit_is_judged_by_the_guard_like_a_bare_one",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-059",
      "requirement": "R-4",
      "test": "tests::kanbanr_guards_only_ever_deny_or_stay_silent",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-cli/src/main.rs"
      ]
    },
    {
      "code": "FTR-059",
      "requirement": "R-5",
      "test": "scm::tests::every_commit_rule_the_guard_applies_a_git_hook_applies_too",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-059",
      "requirement": "R-6",
      "test": "hooks::tests::the_stop_check_blocks_once_and_never_after_another_hooks_block",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-059",
      "requirement": "R-7",
      "test": "hooks::tests::install_and_uninstall_leave_other_tools_entries_in_place",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-059",
      "requirement": "R-8",
      "test": "hookhealth::tests::kanbanr_claude_hooks_dropped_from_settings_are_named",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-059",
      "requirement": "R-8",
      "test": "local_mode::doctor_git_status_and_recover_name_a_hook_another_tool_replaced",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-059",
      "requirement": "R-9",
      "test": "git::tests::the_board_gitignore_gains_lines_and_never_loses_or_reorders_one",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-059",
      "requirement": "R-10",
      "test": "evidence::tests::test_runner_sees_through_known_wrappers",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-059",
      "requirement": "R-10",
      "test": "evidence::tests::a_condensed_test_run_names_the_wrapper_that_condensed_it",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-059",
      "requirement": "R-10",
      "test": "local_mode::capture_says_when_a_wrapper_condensed_a_test_run",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-059",
      "requirement": "R-11",
      "test": "shellwrap::tests::known_wrappers_are_set_aside_by_whole_word",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-060",
      "requirement": "R-1",
      "test": "store::tests::a_tasks_dependencies_footprint_and_estimate_are_recorded",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-060",
      "requirement": "R-1",
      "test": "models::tests::a_tasks_new_fields_are_skipped_when_empty_and_round_trip",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-060",
      "requirement": "R-1",
      "test": "local_mode::task_add_and_edit_record_dependencies_files_and_estimate",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-060",
      "requirement": "R-2",
      "test": "taskgraph::tests::an_unknown_or_cyclic_task_dependency_is_refused",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-060",
      "requirement": "R-3",
      "test": "taskgraph::tests::a_task_is_ready_when_its_dependencies_are_done_its_item_is_at_build_and_no_running_task_writes_its_files",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-060",
      "requirement": "R-3",
      "test": "taskgraph::tests::cross_item_task_dependencies_refine_the_item_dependency",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-060",
      "requirement": "R-3",
      "test": "taskgraph::tests::a_task_without_a_footprint_runs_alone_within_its_item",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-060",
      "requirement": "R-3",
      "test": "local_mode::ready_tasks_lists_the_tasks_free_to_start_and_why_others_wait",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-060",
      "requirement": "R-4",
      "test": "taskgraph::tests::lanes_proposes_conflict_free_tasks_critical_path_first",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-060",
      "requirement": "R-4",
      "test": "taskgraph::tests::the_task_critical_path_follows_estimates_across_items",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-060",
      "requirement": "R-5",
      "test": "agentscope::tests::a_task_scope_records_its_task_on_its_own_branch",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-060",
      "requirement": "R-5",
      "test": "agentscope::tests::a_task_scope_allows_only_its_own_task_state",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-060",
      "requirement": "R-5",
      "test": "agentscope::tests::a_task_scope_is_refused_while_its_task_waits_or_conflicts",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-060",
      "requirement": "R-5",
      "test": "local_mode::two_task_scopes_build_one_item_on_separate_branches",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-060",
      "requirement": "R-6",
      "test": "agentscope::tests::a_tasks_undeclared_and_untouched_files_are_named",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-060",
      "requirement": "R-6",
      "test": "local_mode::scope_drift_names_a_tasks_footprint_drift",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-060",
      "requirement": "R-7",
      "test": "designtasks::tests::a_designs_task_list_is_read_with_dependencies_files_and_estimates",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-060",
      "requirement": "R-7",
      "test": "local_mode::todo_from_design_mirrors_the_design_and_changes_no_state",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-060",
      "requirement": "R-8",
      "test": "taskgraph::tests::ready_and_lanes_stay_within_budget_on_3000_tasks",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-061",
      "requirement": "R-1",
      "test": "forecast::tests::the_critical_path_and_widest_parallelism_of_a_fixture_graph",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-061",
      "requirement": "R-1",
      "test": "forecast::tests::unestimated_tasks_and_untasked_items_are_named_not_invented",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-061",
      "requirement": "R-2",
      "test": "forecast::tests::the_forecast_for_one_four_and_eight_lanes",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-061",
      "requirement": "R-2",
      "test": "forecast::tests::build_slots_bound_the_lanes_that_help",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-061",
      "requirement": "R-3",
      "test": "store::tests::a_task_state_change_is_logged_with_its_reported_cost",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-061",
      "requirement": "R-3",
      "test": "local_mode::task_state_records_tokens_and_build_time_on_completion",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-061",
      "requirement": "R-4",
      "test": "tasklog::tests::actuals_are_derived_from_recorded_task_events",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-061",
      "requirement": "R-4",
      "test": "tasklog::tests::estimates_are_compared_with_actuals_per_kind_of_task",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-061",
      "requirement": "R-4",
      "test": "tasklog::tests::a_task_of_another_project_with_the_same_local_id_is_never_paired",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-061",
      "requirement": "R-5",
      "test": "local_mode::plan_shows_running_ready_blocked_the_critical_path_and_the_forecast",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-061",
      "requirement": "R-6",
      "test": "view_daemon::the_plan_flow_route_answers_the_forecast",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-061",
      "requirement": "R-6",
      "test": "web::check_plan_flow_shows_running_ready_blocked_and_the_forecast",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-061",
      "requirement": "R-6",
      "test": "web::check_plan_flow_renders_task_text_markdown",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-061",
      "requirement": "R-6",
      "test": "web::check_plan_flow_folds_long_id_lists",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-061",
      "requirement": "R-7",
      "test": "forecast::tests::a_forecast_is_in_hours_and_names_only_dates_a_person_set",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-061",
      "requirement": "R-7",
      "test": "web::check_plan_flow_quotes_no_calendar_days",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-061",
      "requirement": "R-8",
      "test": "sprints::tests::a_sprint_can_state_lanes_and_build_slots_and_day_capacity_still_works",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-061",
      "requirement": "R-9",
      "test": "forecast::tests::the_plan_stays_within_budget_on_3000_tasks",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-062",
      "requirement": "R-1",
      "test": "buildplan::tests::default_slots_leave_two_vcpus_free",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-062",
      "requirement": "R-1",
      "test": "buildrun::tests::a_job_waits_for_a_free_slot_and_no_more_than_the_slots_run_at_once",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-062",
      "requirement": "R-1",
      "test": "local_mode::config_build_shows_and_sets_the_build_settings",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-062",
      "requirement": "R-2",
      "test": "buildplan::tests::waiting_jobs_are_served_by_priority_then_arrival",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-062",
      "requirement": "R-2",
      "test": "buildrun::tests::a_critical_path_task_takes_the_next_free_slot_first",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-062",
      "requirement": "R-3",
      "test": "buildplan::tests::build_rows_are_appended_and_read_back_by_task",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-062",
      "requirement": "R-3",
      "test": "buildrun::tests::each_run_is_recorded_with_its_task_wait_and_run_time",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-062",
      "requirement": "R-4",
      "test": "buildplan::tests::the_build_env_points_cargo_at_the_projects_compiler_cache_with_every_worktree_as_a_base_dir",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-062",
      "requirement": "R-4",
      "test": "buildrun::tests::the_cache_server_is_restarted_for_new_worktrees_only_when_no_build_runs",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-062",
      "requirement": "R-4",
      "test": "buildrun::tests::the_cache_server_holds_no_lock_of_the_build_that_started_it",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-062",
      "requirement": "R-5",
      "test": "buildplan::tests::mold_is_used_only_where_configured_and_present",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-062",
      "requirement": "R-6",
      "test": "buildplan::tests::the_web_bundle_key_follows_its_sources_only",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-062",
      "requirement": "R-6",
      "test": "local_mode::build_web_reuses_the_cached_bundle_for_unchanged_sources",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-062",
      "requirement": "R-6",
      "test": "buildrun::tests::a_kept_bundle_for_the_current_sources_goes_to_the_build",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-062",
      "requirement": "R-7",
      "test": "buildplan::tests::a_task_check_runs_the_changed_modules_tests_and_checks_dependents",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-062",
      "requirement": "R-7",
      "test": "buildplan::tests::a_merge_check_tests_the_changed_crates_and_their_dependents",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-062",
      "requirement": "R-7",
      "test": "buildplan::tests::a_lockfile_toolchain_or_build_script_change_runs_the_full_suite",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-062",
      "requirement": "R-7",
      "test": "buildplan::tests::web_and_docs_changes_run_their_checks_only",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-062",
      "requirement": "R-7",
      "test": "buildplan::tests::a_crate_with_a_library_runs_its_modules_through_the_library",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-062",
      "requirement": "R-7",
      "test": "buildplan::tests::a_line_check_without_a_rust_workspace_runs_no_cargo_checks",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-062",
      "requirement": "R-8",
      "test": "buildplan::tests::the_queue_takes_entries_by_priority_and_batches_one_target",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-062",
      "requirement": "R-8",
      "test": "buildplan::tests::a_red_batch_is_retried_one_entry_at_a_time",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-062",
      "requirement": "R-8",
      "test": "local_mode::the_merge_queue_integrates_branches_one_at_a_time_on_the_last",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-062",
      "requirement": "R-8",
      "test": "local_mode::the_merge_queue_refuses_a_red_or_conflicting_branch_and_leaves_the_line",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-062",
      "requirement": "R-8",
      "test": "mergequeue::tests::the_failed_checks_are_read_from_a_check_runs_summary",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-062",
      "requirement": "R-8",
      "test": "local_mode::a_build_scoped_agent_may_not_run_the_merge_queue",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-062",
      "requirement": "R-9",
      "test": "local_mode::build_bench_records_before_and_after_rows_for_each_scenario",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-062",
      "requirement": "R-10",
      "test": "buildrun::tests::a_free_slot_adds_under_200_ms",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-076",
      "requirement": "R-1",
      "test": "web::check_charter_page_shows_every_charter_field",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-076",
      "requirement": "R-2",
      "test": "charterview::tests::goal_progress_matches_the_overview_goal_counts",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-076",
      "requirement": "R-2",
      "test": "charterview::tests::a_goal_no_item_serves_reads_as_unserved",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-076",
      "requirement": "R-2",
      "test": "web::check_charter_goal_rows_link_to_their_items",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-076",
      "requirement": "R-3",
      "test": "web::check_charter_lists_are_tables_with_nothing_dropped",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-076",
      "requirement": "R-4",
      "test": "charterview::tests::the_way_travelled_lists_shipped_releases_in_ship_order_and_the_next_one",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-076",
      "requirement": "R-4",
      "test": "charterview::tests::an_undated_next_release_carries_no_date",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-076",
      "requirement": "R-4",
      "test": "charterview::tests::goal_marks_per_release_count_what_the_items_list_shows",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-076",
      "requirement": "R-5",
      "test": "charterview::tests::goal_series_rises_with_each_release_from_todays_evidence",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-076",
      "requirement": "R-5",
      "test": "web::check_growth_chart_has_a_table_and_one_axis",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-076",
      "requirement": "R-6",
      "test": "charterview::tests::lesson_counts_match_the_lessons_list",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-076",
      "requirement": "R-6",
      "test": "charterview::tests::a_citation_is_a_whole_token_never_a_substring",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-076",
      "requirement": "R-6",
      "test": "charterview::tests::lessons_fall_into_the_release_cycle_they_were_learned_in",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-076",
      "requirement": "R-7",
      "test": "charterview::tests::each_goal_carries_the_lessons_that_name_it",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-076",
      "requirement": "R-7",
      "test": "web::check_charter_goal_rows_show_their_lessons",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-076",
      "requirement": "R-8",
      "test": "charterview::tests::recent_wins_are_the_latest_finished_items_that_serve_a_goal",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-076",
      "requirement": "R-8",
      "test": "web::check_charter_since_last_visit_counts_what_changed",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-076",
      "requirement": "R-9",
      "test": "charterview::tests::a_fresh_project_has_empty_sections_not_errors",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-076",
      "requirement": "R-9",
      "test": "web::check_charter_fresh_project_says_so_plainly",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-076",
      "requirement": "R-10",
      "test": "web::check_charter_charts_have_tables_and_links",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-076",
      "requirement": "R-10",
      "test": "web::check_charter_says_when_it_was_read",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-076",
      "requirement": "R-11",
      "test": "monitor_reads::the_charter_page_reads_stay_within_their_byte_budget",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-076",
      "requirement": "R-11",
      "test": "view_daemon::the_charter_progress_read_meets_its_budget",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-078",
      "requirement": "R-1",
      "test": "web::check_board_every_item_is_in_exactly_one_group",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-078",
      "requirement": "R-1",
      "test": "web::check_board_has_no_pager",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-078",
      "requirement": "R-2",
      "test": "web::check_board_start_lane_groups_follow_their_rules",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-078",
      "requirement": "R-2",
      "test": "web::check_board_waiting_on_you_agrees_with_the_card_hint",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-078",
      "requirement": "R-3",
      "test": "web::check_board_active_lane_groups_follow_their_rules",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-078",
      "requirement": "R-4",
      "test": "web::check_board_finished_lane_shows_the_current_window_only",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-078",
      "requirement": "R-4",
      "test": "web::check_board_completed_is_finished_on_a_legacy_config",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-078",
      "requirement": "R-5",
      "test": "web::check_board_groups_are_disclosure_buttons",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-078",
      "requirement": "R-5",
      "test": "web::check_board_closed_group_shows_its_count_and_oldest",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-078",
      "requirement": "R-6",
      "test": "web::check_board_state_lives_in_the_url",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-078",
      "requirement": "R-7",
      "test": "web::check_board_lane_bar_has_a_table_and_filters",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-078",
      "requirement": "R-8",
      "test": "monitorindex::tests::lane_flow_counts_moves_in_and_out_by_day",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-078",
      "requirement": "R-8",
      "test": "monitorindex::tests::an_item_enters_its_status_on_its_last_move_into_it",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-078",
      "requirement": "R-8",
      "test": "web::check_board_flow_line_counts_the_last_seven_days",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-078",
      "requirement": "R-9",
      "test": "web::check_board_insight_is_one_line_chosen_by_rule",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-078",
      "requirement": "R-10",
      "test": "readiness::tests::check_counts_add_up_to_what_the_stage_lacks",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-078",
      "requirement": "R-10",
      "test": "readiness::tests::a_family_the_gate_does_not_ask_reads_as_not_asked",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-078",
      "requirement": "R-10",
      "test": "web::check_board_card_draws_tasks_and_the_next_stage_checks",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-078",
      "requirement": "R-10",
      "test": "web::check_stepper_takes_its_words",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-078",
      "requirement": "R-11",
      "test": "web::check_board_cards_say_it_in_words",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-078",
      "requirement": "R-12",
      "test": "readiness::tests::a_card_carries_its_last_change_its_proof_and_its_current_task",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-078",
      "requirement": "R-12",
      "test": "web::check_board_card_fact_follows_the_priority_order",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-078",
      "requirement": "R-13",
      "test": "web::check_board_last_look_is_kept_in_this_browser",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-078",
      "requirement": "R-14",
      "test": "web::check_board_quiet_groups_draw_one_line_rows",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-078",
      "requirement": "R-15",
      "test": "web::check_board_groups_order_by_closeness_newest_or_priority",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-078",
      "requirement": "R-16",
      "test": "web::check_board_offers_no_move",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-078",
      "requirement": "R-16",
      "test": "web::standalone_is_read_only",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-078",
      "requirement": "R-17",
      "test": "web::check_board_reads_an_older_daemon",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-078",
      "requirement": "R-18",
      "test": "monitor_reads::the_board_page_reads_stay_within_their_byte_budget",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-078",
      "requirement": "R-18",
      "test": "view_daemon::the_board_reads_meet_their_budget",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-078",
      "requirement": "R-19",
      "test": "web::check_board_renders_450_items_within_budget",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-078",
      "requirement": "R-20",
      "test": "web::check_board_is_keyboard_and_screen_reader_friendly",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-078",
      "requirement": "R-20",
      "test": "web::check_ui_uses_tokens_only",
      "state": "planned",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-078",
      "requirement": "R-20",
      "test": "web::check_contrast_pairs",
      "state": "planned",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "MNT-001",
      "requirement": "R-1",
      "test": "evidence::tests::a_test_name_is_located_by_its_kind_and_never_by_substring",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-001",
      "requirement": "R-1",
      "test": "local_mode::tests_locates_rust_python_web_and_file_names_in_the_project",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-001",
      "requirement": "R-2",
      "test": "evidence::tests::a_vanished_result_lists_its_revision_and_a_likely_rename",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-001",
      "requirement": "R-3",
      "test": "evidence::tests::a_green_at_a_revision_that_lacks_the_test_is_misattributed",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-001",
      "requirement": "R-4",
      "test": "evidence::tests::never_run_and_failing_tests_are_split_by_whether_they_are_written",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-001",
      "requirement": "R-5",
      "test": "evidence::tests::open_manual_and_walkthrough_tests_are_counted_per_item_and_per_release",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-001",
      "requirement": "R-5",
      "test": "local_mode::tests_reports_open_manual_checks_per_release",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-001",
      "requirement": "R-6",
      "test": "evidence::tests::finished_items_without_a_definition_are_split_at_the_charter_date",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-001",
      "requirement": "R-7",
      "test": "evidence::tests::write_returns_vanished_results_to_planned_and_names_their_revisions",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-001",
      "requirement": "R-7",
      "test": "evidence::tests::a_vanished_test_with_a_result_goes_back_to_planned",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-001",
      "requirement": "R-8",
      "test": "local_mode::doctor_summarises_the_evidence_when_run_from_the_project_folder",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-002",
      "requirement": "R-1",
      "test": "test_docs_layout.TestLayout.test_summary_paths_match_the_pre_rename_summary",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-002",
      "requirement": "R-1",
      "test": "test_docs_layout.TestLayout.test_book_source_is_docs_guide",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-002",
      "requirement": "R-2",
      "test": "test_docs_layout.TestLayout.test_no_live_reference_to_docs_src_remains",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-002",
      "requirement": "R-2",
      "test": "diagrams::tests::the_books_diagrams_pass_the_lint",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-002",
      "requirement": "R-2",
      "test": "server::contract_matches_openapi",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-server/tests/contract.rs"
      ]
    },
    {
      "code": "MNT-002",
      "requirement": "R-3",
      "test": "releases::tests::a_patch_of_an_older_release_prepares_at_the_paths_its_branch_has",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-002",
      "requirement": "R-3",
      "test": "releases::tests::a_listing_missing_on_the_branch_falls_back_to_an_earlier_configured_path",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-002",
      "requirement": "R-3",
      "test": "releases::tests::prepare_paths_fall_back_only_when_todays_path_is_absent_on_the_branch",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-002",
      "requirement": "R-3",
      "test": "releaseprep::tests::resolve_on_branch_prefers_todays_path_then_the_newest_earlier_one",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-002",
      "requirement": "R-3",
      "test": "releases::tests::a_patch_links_its_parent_notes_from_the_template_its_own_notes_came_from",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-002",
      "requirement": "R-3",
      "test": "releases::tests::a_pre_move_patch_draft_is_redrafted_when_stale",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-002",
      "requirement": "R-4",
      "test": "releases::tests::notes_are_read_at_the_path_they_were_written_to_after_the_path_changes",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-002",
      "requirement": "R-4",
      "test": "releases::tests::a_release_with_no_recorded_path_is_found_at_an_earlier_configured_path",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-002",
      "requirement": "R-4",
      "test": "local_mode::release_notes_of_a_release_shipped_before_the_move_still_print",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-002",
      "requirement": "R-4",
      "test": "releases::tests::missing_notes_name_every_path_tried",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-002",
      "requirement": "R-5",
      "test": "test_docs_layout.TestLayout.test_docs_system_exists_and_is_not_in_the_book",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-002",
      "requirement": "R-5",
      "test": "diagrams::tests::the_books_diagrams_pass_the_lint",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-007",
      "requirement": "R-1",
      "test": "test_ci_local.WorkflowsAreClassified.test_ci_local_every_step_is_classified_and_every_vars_value_has_a_local_stand_in",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-007",
      "requirement": "R-2",
      "test": "test_pipeline_practices.BuildEnvironment.test_every_compiling_job_sets_the_ci_build_environment",
      "state": "green",
      "found": true,
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "MNT-007",
      "requirement": "R-2",
      "test": "test_pipeline_practices.Timeouts.test_every_job_has_a_timeout_and_compiling_jobs_get_sixty_minutes",
      "state": "green",
      "found": true,
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "MNT-007",
      "requirement": "R-3",
      "test": "test_pipeline_practices.Cache.test_rust_cache_saves_only_from_main_under_a_shared_key",
      "state": "green",
      "found": true,
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "MNT-007",
      "requirement": "R-5",
      "test": "test_ci_local.HeavySteps.test_heavy_steps_take_the_lock_and_the_memory_cap_when_the_tools_exist",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-007",
      "requirement": "R-5",
      "test": "test_ci_local.HeavySteps.test_heavy_steps_run_plainly_without_flock_or_systemd_run",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-007",
      "requirement": "R-6",
      "test": "test_pipeline_practices.Tiers.test_dependency_proofs_run_on_dependency_changes_nightly_on_demand_and_at_release",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-007",
      "requirement": "R-6",
      "test": "test_pipeline_practices.Tiers.test_ci_yml_holds_no_dependency_only_proof",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-007",
      "requirement": "R-7",
      "test": "test_pipeline_practices.Toolchain.test_every_workflow_and_the_dockerfile_name_the_pinned_toolchain",
      "state": "green",
      "found": true,
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "MNT-007",
      "requirement": "R-8",
      "test": "atomic::tests::a_symlinked_target_is_resolved_without_a_verbatim_prefix",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-007",
      "requirement": "R-8",
      "test": "git::tests::a_path_inside_the_workdir_is_relative_and_slash_joined_without_a_verbatim_prefix",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-007",
      "requirement": "R-8",
      "test": "yaml::tests::a_path_with_backslashes_round_trips",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-007",
      "requirement": "R-8",
      "test": "test_pipeline_practices.Portability.test_unix_only_apis_are_behind_cfg_unix",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-007",
      "requirement": "R-9",
      "test": "test_pipeline_practices.Release.test_the_release_has_its_own_concurrency_group_and_a_layer_cache",
      "state": "green",
      "found": true,
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "MNT-007",
      "requirement": "R-9",
      "test": "test_ci_local.ImageBuild.test_the_dockerfile_declares_the_refresh_before_its_package_layer",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-009",
      "requirement": "R-1",
      "test": "vocab::tests::iso_tags_are_stored_in_their_canonical_spelling",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-009",
      "requirement": "R-1",
      "test": "vocab::tests::a_tag_carried_unchanged_is_kept_as_stored",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-009",
      "requirement": "R-1",
      "test": "local_mode::feature_define_stores_the_canonical_iso_spelling",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-009",
      "requirement": "R-2",
      "test": "vocab::tests::an_unknown_iso_tag_is_refused_with_the_nine_and_portability_names_flexibility",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-009",
      "requirement": "R-3",
      "test": "adr::tests::adr_new_writes_one_spelling_and_refuses_an_unknown_value",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-009",
      "requirement": "R-3",
      "test": "local_mode::adr_new_refuses_an_unknown_zachman_column",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-009",
      "requirement": "R-4",
      "test": "adr::tests::an_adr_is_read_in_canonical_form_whatever_its_case",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-009",
      "requirement": "R-5",
      "test": "doctor::tests::a_quality_spelled_two_ways_counts_as_one",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-009",
      "requirement": "R-5",
      "test": "vocab::tests::the_tallies_count_each_value_once_whatever_its_spelling",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-009",
      "requirement": "R-6",
      "test": "doctor::tests::doctor_warns_of_an_adr_naming_an_unknown_zachman_column",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-010",
      "requirement": "R-1",
      "test": "test_pipeline_practices.Tests.test_ci_make_test_and_make_ci_run_the_one_test_script",
      "state": "green",
      "found": true,
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "MNT-010",
      "requirement": "R-1",
      "test": "test_ci_local.TestScript.test_nextest_runs_when_it_answers_and_doctests_follow",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-010",
      "requirement": "R-1",
      "test": "test_ci_local.TestScript.test_cargo_test_runs_when_nextest_is_absent",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-010",
      "requirement": "R-1",
      "test": "test_ci_local.TestScript.test_doctests_run_after_a_failed_nextest_run_and_the_script_fails",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-010",
      "requirement": "R-2",
      "test": "test_ci_local.TestScript.test_the_runner_can_be_chosen",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-010",
      "requirement": "R-3",
      "test": "test_ci_local.TestScript.test_the_ignored_suite_runs_through_the_script_both_ways",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-010",
      "requirement": "R-4",
      "test": "test_pipeline_practices.Tests.test_nextest_config_writes_junit_names_slow_tests_and_never_fails_fast",
      "state": "green",
      "found": true,
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "MNT-010",
      "requirement": "R-4",
      "test": "test_check_junit.JunitReport.test_a_report_with_a_time_on_every_test_passes",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-010",
      "requirement": "R-4",
      "test": "test_check_junit.JunitReport.test_a_report_missing_a_time_or_with_no_test_fails",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-010",
      "requirement": "R-5",
      "test": "test_pipeline_practices.Tests.test_ci_installs_a_pinned_nextest_checks_and_uploads_each_systems_junit_report",
      "state": "green",
      "found": true,
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "MNT-010",
      "requirement": "R-6",
      "test": "test_ci_local.KeptRuns.test_the_test_steps_output_and_report_are_kept_per_run",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-010",
      "requirement": "R-6",
      "test": "test_ci_local.KeptRuns.test_a_run_without_a_report_says_so_in_its_folder",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-010",
      "requirement": "R-7",
      "test": "project::tests::every_test_process_runs_inside_the_board_fence",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-010",
      "requirement": "R-7",
      "test": "test_ci_local.WorkflowsAreClassified.test_ci_local_every_step_is_classified_and_every_vars_value_has_a_local_stand_in",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-011",
      "requirement": "R-2",
      "test": "models::tests::a_change_to_tests_only_is_told_apart",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-011",
      "requirement": "R-2",
      "test": "store::tests::approving_a_tests_only_change_records_its_scope",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-011",
      "requirement": "R-3",
      "test": "judgement::tests::a_second_manual_test_is_refused",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-011",
      "requirement": "R-3",
      "test": "judgement::tests::observable_wording_is_refused_with_the_kind_to_use",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-012",
      "requirement": "R-1",
      "test": "test_privacy_scan.HeadScan.test_every_match_in_a_tracked_file_is_listed_with_its_place",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-012",
      "requirement": "R-2",
      "test": "test_privacy_scan.Patterns.test_built_in_patterns_match_and_allow_lines_suppress",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-012",
      "requirement": "R-3",
      "test": "test_privacy_scan.HistoryScan.test_a_history_only_match_is_reported_and_the_repository_is_unchanged",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-012",
      "requirement": "R-4",
      "test": "test_privacy_scan.Report.test_the_summary_names_no_matched_text",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-012",
      "requirement": "R-5",
      "test": "test_privacy_scan.Report.test_an_output_folder_inside_a_board_is_refused",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-014",
      "requirement": "R-1",
      "test": "git::tests::one_read_walks_history_once",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-014",
      "requirement": "R-1",
      "test": "git::tests::touches_list_exact_path_changes_newest_first",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-014",
      "requirement": "R-1",
      "test": "git::tests::blob_at_gives_the_tree_state_at_a_commit",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-014",
      "requirement": "R-1",
      "test": "git::tests::path_history_versions_ignore_merge_records",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-014",
      "requirement": "R-1",
      "test": "git::tests::shared_walk_gives_the_answers_of_file_versions",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-014",
      "requirement": "R-1",
      "test": "git::tests::doc_history_from_the_shared_walk_matches_the_single_walk",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-014",
      "requirement": "R-1",
      "test": "git::tests::a_history_with_merges_falls_back_to_the_full_walk",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-014",
      "requirement": "R-1",
      "test": "git::tests::a_new_commit_extends_the_walk",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-014",
      "requirement": "R-1",
      "test": "git::tests::a_rewritten_head_walks_in_full",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-014",
      "requirement": "R-2",
      "test": "git::tests::shared_walk_gives_the_answers_of_file_history",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-014",
      "requirement": "R-3",
      "test": "git::perf::board_read_on_ten_thousand_commits",
      "state": "green",
      "found": true,
      "defined_at_rev": false,
      "elsewhere": [
        "api/crates/kanbanr-core/src/git.rs"
      ]
    },
    {
      "code": "MNT-019",
      "requirement": "R-1",
      "test": "web::check_needs_you_in_delegated_mode_reads_yours_decided_held",
      "state": "planned",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "MNT-019",
      "requirement": "R-1",
      "test": "web::check_card_shows_delegated_gaps_as_claudes",
      "state": "planned",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "MNT-019",
      "requirement": "R-1",
      "test": "test_docs_layout.TestAgentNeutral.test_product_text_names_no_agent_vendor_outside_the_adapter",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-019",
      "requirement": "R-2",
      "test": "recover::tests::the_held_line_names_each_delegation",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-019",
      "requirement": "R-2",
      "test": "attention::tests::lines_cover_every_waiting_kind_with_counts_and_links",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-019",
      "requirement": "R-2",
      "test": "local_mode::patch_release_reports_forward_merge",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-019",
      "requirement": "R-2",
      "test": "local_mode::help_names_the_claude_code_adapter_and_no_vendor_elsewhere",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-019",
      "requirement": "R-3",
      "test": "test_docs_layout.TestAgentNeutral.test_product_text_names_no_agent_vendor_outside_the_adapter",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-019",
      "requirement": "R-3",
      "test": "test_guides.WordingTests.every_with_claude_guide_explains_the_interface_question",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-019",
      "requirement": "R-4",
      "test": "test_docs_layout.TestAgentNeutral.test_product_text_names_no_agent_vendor_outside_the_adapter",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-019",
      "requirement": "R-4",
      "test": "test_docs_layout.TestAgentNeutral.test_the_scan_flags_a_planted_mention_and_spares_the_adapter",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-019",
      "requirement": "R-5",
      "test": "prepared::tests::claudes_confirmation_of_a_prepared_record_is_refused",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-019",
      "requirement": "R-5",
      "test": "origin::tests::claude_is_refused_every_verdict_and_a_person_none",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-019",
      "requirement": "R-5",
      "test": "local_mode::signoff_under_a_delegation_still_prints_claude_under_it",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-019",
      "requirement": "R-5",
      "test": "test_docs_layout.TestLayout.test_summary_paths_match_the_pre_rename_summary",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "MNT-019",
      "requirement": "R-5",
      "test": "contract::contract_matches_openapi",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-001",
      "requirement": "R-1",
      "test": "releases::tests::move_main_redates_the_release",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-001",
      "requirement": "R-2",
      "test": "releases::tests::cut_plan_warns_of_a_stale_date",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-001",
      "requirement": "R-3",
      "test": "cli_release_redate",
      "state": "green",
      "found": true,
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "DEF-002",
      "requirement": "R-1",
      "test": "spec_file_refuses_an_empty_file",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-003",
      "requirement": "R-1",
      "test": "readiness::tests::open_manual_tests_are_named",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-003",
      "requirement": "R-1",
      "test": "check_names_an_open_manual_test",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-004",
      "requirement": "R-1",
      "test": "tests::no_charter_warns_what_a_gate_would_refuse",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "DEF-004",
      "requirement": "R-2",
      "test": "tests::no_charter_is_silent_when_the_gate_would_pass",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "DEF-005",
      "requirement": "R-1",
      "test": "releases::tests::cut_copies_the_shipped_notes_to_the_board",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-006",
      "requirement": "R-1",
      "test": "retro::tests::proven_says_how_many_have_a_test_open",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-006",
      "requirement": "R-2",
      "test": "retro::tests::defect_lines_are_told_apart",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-007",
      "requirement": "R-1",
      "test": "start_refused_by_its_gate_makes_no_branch",
      "state": "green",
      "found": true,
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "DEF-007",
      "requirement": "R-2",
      "test": "start_with_override_still_branches",
      "state": "green",
      "found": true,
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "DEF-008",
      "requirement": "R-1",
      "test": "redefine_keeps_the_approval_history",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "DEF-008",
      "requirement": "R-2",
      "test": "redefine_keeps_the_signoffs_and_lapses_them",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "DEF-008",
      "requirement": "R-3",
      "test": "redefine_does_not_double_history_the_file_holds",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "DEF-008",
      "requirement": "R-4",
      "test": "feature_define_from_a_file_keeps_history",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-009",
      "requirement": "R-1",
      "test": "feature_show_json_is_the_item",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-009",
      "requirement": "R-2",
      "test": "why_json_names_the_requirement_and_goal",
      "state": "green",
      "found": true,
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "DEF-009",
      "requirement": "R-2",
      "test": "why_json_without_a_reference_is_empty_not_text",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-009",
      "requirement": "R-3",
      "test": "board_json_lists_states_and_items",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-009",
      "requirement": "R-4",
      "test": "every_read_command_prints_json_with_the_flag",
      "state": "green",
      "found": true,
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "DEF-010",
      "requirement": "R-1",
      "test": "help_prints_usage_and_runs_nothing",
      "state": "green",
      "found": false,
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "DEF-010",
      "requirement": "R-2",
      "test": "unknown_argument_is_refused_and_runs_nothing",
      "state": "green",
      "found": false,
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "DEF-010",
      "requirement": "R-3",
      "test": "ci_local_sh_passes_help_through",
      "state": "green",
      "found": false,
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "DEF-011",
      "requirement": "R-1",
      "test": "why_names_the_branch_item_for_an_uncommitted_line",
      "state": "green",
      "found": true,
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "DEF-011",
      "requirement": "R-2",
      "test": "why_says_uncommitted_when_no_branch_names_an_item",
      "state": "green",
      "found": true,
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "DEF-011",
      "requirement": "R-3",
      "test": "why_prefers_the_annotation_on_an_uncommitted_line",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-011",
      "requirement": "R-4",
      "test": "why_still_reports_a_committed_orphan_line",
      "state": "green",
      "found": true,
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "DEF-012",
      "requirement": "R-1",
      "test": "commits_for_work_past_build_are_not_errors_without_an_integrate_role",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/gitdrift.rs"
      ]
    },
    {
      "code": "DEF-012",
      "requirement": "R-1",
      "test": "git_doctor_no_integrate_role_status_past_build_is_clean",
      "state": "red",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "DEF-012",
      "requirement": "R-2",
      "test": "commits_for_unintegrated_work_on_a_line_are_errors",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/gitdrift.rs"
      ]
    },
    {
      "code": "DEF-012",
      "requirement": "R-2",
      "test": "git_doctor_unfinished_commits_on_line",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-012",
      "requirement": "R-3",
      "test": "a_declared_integrate_role_decides_what_is_integrated",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/gitmodel.rs"
      ]
    },
    {
      "code": "DEF-013",
      "requirement": "R-1",
      "test": "the_review_queue_lists_finished_work_whose_approval_lapsed",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "DEF-013",
      "requirement": "R-2",
      "test": "the_review_queue_lists_finished_work_whose_approval_lapsed",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "DEF-013",
      "requirement": "R-2",
      "test": "the_review_queue_asks_only_where_agreement_still_matters",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "DEF-013",
      "requirement": "R-3",
      "test": "the_review_queue_lists_finished_work_whose_approval_lapsed",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "DEF-013",
      "requirement": "R-4",
      "test": "the_review_queue_lists_finished_work_whose_approval_lapsed",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "DEF-013",
      "requirement": "R-5",
      "test": "the_review_queue_lists_finished_work_whose_approval_lapsed",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "DEF-014",
      "requirement": "R-1",
      "test": "library::tests::drift_ignores_a_cadence_the_process_leaves_to_the_project",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-014",
      "requirement": "R-1",
      "test": "library::tests::drift_ignores_a_cadence_chosen_on_the_default_process",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-014",
      "requirement": "R-2",
      "test": "library::tests::drift_still_reports_a_gate_edit_when_cadence_is_on",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-014",
      "requirement": "R-2",
      "test": "library::tests::drift_of_a_process_with_its_own_cadence_is_unchanged",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-015",
      "requirement": "R-1",
      "test": "tests::the_guard_lets_an_agent_use_a_temporary_board",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-cli/src/main.rs"
      ]
    },
    {
      "code": "DEF-015",
      "requirement": "R-1",
      "test": "local_mode::an_agent_walks_a_process_through_on_a_temporary_board",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-015",
      "requirement": "R-2",
      "test": "tests::the_guard_still_refuses_a_real_board_for_an_agent",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-cli/src/main.rs"
      ]
    },
    {
      "code": "DEF-015",
      "requirement": "R-2",
      "test": "tests::a_copy_of_the_board_that_holds_scopes_is_not_temporary",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-cli/src/main.rs"
      ]
    },
    {
      "code": "DEF-015",
      "requirement": "R-3",
      "test": "tests::the_guard_resolves_tmpdir_and_names_where_an_agent_may_work",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-cli/src/main.rs"
      ]
    },
    {
      "code": "DEF-015",
      "requirement": "R-4",
      "test": "agentscope::tests::the_brief_says_what_a_temporary_board_is",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-015",
      "requirement": "R-5",
      "test": "agentscope::tests::a_temporary_board_is_one_rule",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-016",
      "requirement": "R-1",
      "test": "shipped_notes_book_links_are_not_broken",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/doctor.rs"
      ]
    },
    {
      "code": "DEF-016",
      "requirement": "R-2",
      "test": "shipped_notes_still_report_an_unknown_item",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/doctor.rs"
      ]
    },
    {
      "code": "DEF-016",
      "requirement": "R-3",
      "test": "other_docs_still_report_a_broken_link",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/doctor.rs"
      ]
    },
    {
      "code": "DEF-017",
      "requirement": "R-1",
      "test": "a_coordinator_worktree_commits_under_the_ordinary_hooks",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-017",
      "requirement": "R-2",
      "test": "an_agent_worktree_without_a_scope_is_still_refused",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-017",
      "requirement": "R-3",
      "test": "a_bound_scope_holds_whatever_the_worktree_is_called",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/agentscope.rs"
      ]
    },
    {
      "code": "DEF-018",
      "requirement": "R-1",
      "test": "sprints::tests::unplan_takes_an_item_out_of_its_sprint_and_leaves_the_rest",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-018",
      "requirement": "R-1",
      "test": "local_mode::sprint_unplan_removes_one_item_and_says_so",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-018",
      "requirement": "R-2",
      "test": "sprints::tests::unplan_names_an_item_that_was_in_no_sprint",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-018",
      "requirement": "R-3",
      "test": "sprints::tests::unplan_refuses_a_closed_sprint_and_an_unknown_item_before_changing_anything",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-018",
      "requirement": "R-4",
      "test": "sprints::tests::unplan_needs_sprints_switched_on",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-018",
      "requirement": "R-5",
      "test": "batch::tests::an_unknown_field_refuses_the_batch_and_names_it",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-018",
      "requirement": "R-5",
      "test": "dispatch::tests::a_batch_with_an_unknown_field_writes_nothing",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-018",
      "requirement": "R-5",
      "test": "local_mode::batch_feature_edit_with_a_sprint_is_refused_not_applied",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-018",
      "requirement": "R-6",
      "test": "batch::tests::the_refusal_for_sprint_points_to_sprint_plan_and_unplan",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-018",
      "requirement": "R-7",
      "test": "batch::tests::every_field_in_the_books_batch_examples_is_still_accepted",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-019",
      "requirement": "R-1",
      "test": "tests::signing_off_a_planned_item_waits_for_the_cut",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "DEF-019",
      "requirement": "R-2",
      "test": "tests::finishing_the_last_task_of_a_planned_item_waits_for_the_cut",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "DEF-019",
      "requirement": "R-2",
      "test": "tests::a_batch_that_ticks_the_last_task_waits_for_the_cut",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "DEF-019",
      "requirement": "R-3",
      "test": "tests::the_cut_moves_an_item_that_waited_for_it",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "DEF-019",
      "requirement": "R-4",
      "test": "tests::an_item_in_no_release_still_finishes_on_its_last_task",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "DEF-019",
      "requirement": "R-4",
      "test": "tests::auto_advance_respects_the_gate",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "DEF-019",
      "requirement": "R-5",
      "test": "tests::a_planned_item_cannot_be_moved_to_its_end_without_a_reason",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "DEF-019",
      "requirement": "R-5",
      "test": "tests::a_reason_lets_a_person_move_it_and_stays_on_the_item",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "DEF-019",
      "requirement": "R-6",
      "test": "tests::the_cut_moves_a_held_item_without_a_reason",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "DEF-019",
      "requirement": "R-7",
      "test": "config::tests::togaf_has_no_edge_from_implementation_to_operations",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-019",
      "requirement": "R-8",
      "test": "local_mode::signoff_release_says_the_item_waits_for_the_cut",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-020",
      "requirement": "R-1",
      "test": "readiness::tests::card_next_stage_counts_match_check",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-020",
      "requirement": "R-1",
      "test": "web::card_counts_match_check",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-020",
      "requirement": "R-2",
      "test": "readiness::tests::card_marks_the_immediate_next_stage",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-020",
      "requirement": "R-2",
      "test": "web::card_names_only_the_immediate_stage",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-020",
      "requirement": "R-3",
      "test": "readiness::tests::card_counts_what_is_the_users",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-020",
      "requirement": "R-3",
      "test": "web::card_says_who_it_waits_on",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-020",
      "requirement": "R-4",
      "test": "readiness::tests::next_stage_names_signoffs_and_open_tasks",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-021",
      "requirement": "R-1",
      "test": "doctor_warns_only_about_the_current_stage",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "DEF-021",
      "requirement": "R-2",
      "test": "doctor_warns_only_about_the_current_stage",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "DEF-021",
      "requirement": "R-3",
      "test": "doctor_counts_what_the_next_stage_asks",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "DEF-021",
      "requirement": "R-3",
      "test": "doctor_ahead_counts_are_not_issues",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "DEF-021",
      "requirement": "R-4",
      "test": "doctor_warns_when_the_current_stage_is_no_longer_met",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "DEF-021",
      "requirement": "R-5",
      "test": "doctor_ahead_counts_are_not_issues",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "DEF-021",
      "requirement": "R-6",
      "test": "local_mode::doctor_prints_what_later_stages_ask_apart_from_warnings",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-022",
      "requirement": "R-1",
      "test": "git::tests::shared_history_gives_the_answers_of_the_single_doc_walk",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-022",
      "requirement": "R-1",
      "test": "git::tests::doc_changed_since_compares_with_the_commit_at_entry",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-022",
      "requirement": "R-2",
      "test": "git::tests::shared_history_opens_the_repository_and_walks_once",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-022",
      "requirement": "R-2",
      "test": "readiness::tests::next_gates_for_many_items_share_one_history",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-022",
      "requirement": "R-3",
      "test": "readiness::tests::no_declared_docs_reads_no_history",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-022",
      "requirement": "R-4",
      "test": "review::perf::review_on_a_board_with_many_commits_and_doc_refs",
      "state": "green",
      "found": true,
      "defined_at_rev": false,
      "elsewhere": [
        "api/crates/kanbanr-core/src/review.rs"
      ]
    },
    {
      "code": "DEF-022",
      "requirement": "R-5",
      "test": "web::live_ticks_settle_before_refetch",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-022",
      "requirement": "R-6",
      "test": "readiness::tests::docs_updated_gate",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-022",
      "requirement": "R-6",
      "test": "affects_docs_unknown_and_undeclared_reported",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/doctor.rs"
      ]
    },
    {
      "code": "DEF-023",
      "requirement": "R-1",
      "test": "agentscope::tests::a_bound_scopes_brief_has_no_claim_step",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-023",
      "requirement": "R-1",
      "test": "local_mode::scope_issued_with_a_worktree_prints_no_claim_step",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-023",
      "requirement": "R-2",
      "test": "agentscope::tests::brief_names_item_branch_and_claim",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-023",
      "requirement": "R-2",
      "test": "local_mode::scope_issue_records_and_prints_the_brief",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-023",
      "requirement": "R-3",
      "test": "agentscope::tests::a_bound_scopes_brief_has_no_claim_step",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-024",
      "requirement": "R-1",
      "test": "origin::a_request_for_another_host_is_refused",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-024",
      "requirement": "R-2",
      "test": "origin::another_origin_gets_no_cross_origin_headers",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-024",
      "requirement": "R-3",
      "test": "origin::a_write_without_the_token_is_refused",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-024",
      "requirement": "R-3",
      "test": "origin::a_write_from_another_origin_is_refused",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-024",
      "requirement": "R-4",
      "test": "origin::the_monitors_own_page_writes_as_before",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-024",
      "requirement": "R-4",
      "test": "view_daemon::writes_from_the_page_record_a_signoff",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-024",
      "requirement": "R-5",
      "test": "origin::each_start_gets_a_new_token_in_the_page",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-025",
      "requirement": "R-1",
      "test": "atomic::tests::the_old_file_stays_whole_until_the_rename",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-025",
      "requirement": "R-1",
      "test": "atomic::tests::a_reader_never_sees_a_partial_file",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-025",
      "requirement": "R-2",
      "test": "atomic::tests::a_failed_write_leaves_the_old_file_and_no_temporary_file",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-025",
      "requirement": "R-2",
      "test": "atomic::tests::a_missing_folder_is_an_error_and_makes_nothing",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-025",
      "requirement": "R-3",
      "test": "store::tests::an_item_is_saved_by_replacing_its_files",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-025",
      "requirement": "R-3",
      "test": "atomic_writes::a_save_leaves_no_temporary_file_behind",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-025",
      "requirement": "R-4",
      "test": "atomic_writes::no_other_write_path_remains",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-025",
      "requirement": "R-4",
      "test": "atomic_writes::every_listed_exception_still_exists",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-025",
      "requirement": "R-5",
      "test": "atomic::tests::the_old_files_permissions_are_kept",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-025",
      "requirement": "R-5",
      "test": "atomic::tests::a_link_is_written_through",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-025",
      "requirement": "R-6",
      "test": "store::tests::a_leftover_temporary_file_is_not_read_as_board_data",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-025",
      "requirement": "R-6",
      "test": "git::tests::the_board_ignores_leftover_temporary_files",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-025",
      "requirement": "R-7",
      "test": "doctor::tests::a_stale_temporary_file_is_reported_and_left_alone",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-025",
      "requirement": "R-7",
      "test": "doctor::tests::a_fresh_temporary_file_is_not_reported",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-026",
      "requirement": "R-1",
      "test": "origin::tests::writes_on_a_reachable_bind_are_refused_with_the_reason",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-026",
      "requirement": "R-1",
      "test": "origin::writes_on_a_non_local_bind_refuse_to_start",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-026",
      "requirement": "R-2",
      "test": "view_daemon::an_accepted_non_local_bind_starts_and_says_so",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-026",
      "requirement": "R-2",
      "test": "origin::tests::the_acceptance_is_read_from_the_flag_or_the_variable",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-026",
      "requirement": "R-3",
      "test": "origin::tests::loopback_binds_are_local",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-026",
      "requirement": "R-4",
      "test": "origin::a_read_only_monitor_binds_anywhere",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-026",
      "requirement": "R-5",
      "test": "view_daemon::review_ui_on_a_non_local_bind_is_refused",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-026",
      "requirement": "R-6",
      "test": "origin::tests::an_unreadable_bind_is_refused_when_writes_are_on",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-026",
      "requirement": "R-6",
      "test": "origin::tests::an_unreadable_acceptance_value_is_refused",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-026",
      "requirement": "R-7",
      "test": "view_daemon::a_named_https_origin_is_accepted",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-026",
      "requirement": "R-7",
      "test": "origin::tests::a_named_origin_matches_as_a_browser_writes_it",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-026",
      "requirement": "R-8",
      "test": "view_daemon::an_https_origin_that_was_not_named_is_refused",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-026",
      "requirement": "R-9",
      "test": "origin::tests::a_malformed_origin_is_refused_at_start",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-027",
      "requirement": "R-1",
      "test": "agentscope::tests::a_person_outside_a_session_is_never_scoped",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-027",
      "requirement": "R-1",
      "test": "local_mode::a_person_in_an_agent_worktree_can_install_hooks",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-027",
      "requirement": "R-2",
      "test": "agentscope::tests::a_hook_call_without_agent_id_is_the_coordinator",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-027",
      "requirement": "R-2",
      "test": "tests::the_guard_lets_the_coordinator_run_in_an_agent_worktree",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-cli/src/main.rs"
      ]
    },
    {
      "code": "DEF-027",
      "requirement": "R-3",
      "test": "agentscope::tests::a_dead_scope_stops_its_agent_and_frees_every_other_shell",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-027",
      "requirement": "R-3",
      "test": "tests::the_guard_denies_an_agent_whose_scope_is_revoked",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-cli/src/main.rs"
      ]
    },
    {
      "code": "DEF-027",
      "requirement": "R-3",
      "test": "local_mode::revoking_a_scope_frees_a_shell_standing_in_its_worktree",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-027",
      "requirement": "R-4",
      "test": "tests::the_guard_names_the_way_out_of_an_agent_worktree",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-cli/src/main.rs"
      ]
    },
    {
      "code": "DEF-027",
      "requirement": "R-5",
      "test": "tests::the_guard_keeps_the_coordinator_out_of_agent_worktrees",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-cli/src/main.rs"
      ]
    },
    {
      "code": "DEF-027",
      "requirement": "R-6",
      "test": "tests::capture_finds_its_board_from_the_project_folder",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-cli/src/main.rs"
      ]
    },
    {
      "code": "DEF-027",
      "requirement": "R-6",
      "test": "tests::capture_records_a_coordinators_run_in_a_worktree",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-cli/src/main.rs"
      ]
    },
    {
      "code": "DEF-027",
      "requirement": "R-6",
      "test": "tests::capture_records_only_the_agents_own_item",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-cli/src/main.rs"
      ]
    },
    {
      "code": "DEF-027",
      "requirement": "R-7",
      "test": "agentscope::tests::refusals_name_the_way_out_for_someone_who_is_not_the_agent",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-027",
      "requirement": "R-8",
      "test": "local_mode::scope_issue_needs_the_claude_code_hooks",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-027",
      "requirement": "R-9",
      "test": "skill::tests::skill_keeps_the_coordinator_out_of_agent_worktrees",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-028",
      "requirement": "R-1",
      "test": "origin::tests::an_approval_a_ratification_a_withdrawal_and_a_signoff_record_their_origin",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-028",
      "requirement": "R-2",
      "test": "origin::tests::an_adr_verdict_records_its_origin",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-028",
      "requirement": "R-3",
      "test": "origin::tests::a_promotion_a_confirmation_a_patch_and_a_cut_record_their_origin",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-028",
      "requirement": "R-3",
      "test": "origin::tests::a_cut_made_by_promoting_to_the_last_stage_records_the_same_origin",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-028",
      "requirement": "R-4",
      "test": "origin::tests::the_front_end_names_the_origin_not_the_request",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-028",
      "requirement": "R-4",
      "test": "view_daemon::a_verdict_posted_to_the_monitor_is_recorded_as_monitor",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-028",
      "requirement": "R-4",
      "test": "local_mode::a_verdict_from_a_terminal_and_one_inside_a_claude_session_differ_in_origin",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-028",
      "requirement": "R-5",
      "test": "tests::feature_show_names_the_origin_of_each_verdict",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/export.rs"
      ]
    },
    {
      "code": "DEF-028",
      "requirement": "R-6",
      "test": "origin::tests::an_old_record_reads_as_unknown_and_reading_does_not_rewrite_it",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-028",
      "requirement": "R-6",
      "test": "origin::tests::an_origin_an_older_kanbanr_does_not_know_is_kept_when_it_writes",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-028",
      "requirement": "R-7",
      "test": "origin::tests::a_second_identical_approval_records_nothing",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-028",
      "requirement": "R-7",
      "test": "origin::tests::a_second_identical_signoff_records_nothing_but_a_new_note_or_doc_does",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-028",
      "requirement": "R-7",
      "test": "origin::tests::the_same_verdict_on_changed_text_is_recorded",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-028",
      "requirement": "R-7",
      "test": "local_mode::a_monitor_click_then_a_command_records_one_approval",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-028",
      "requirement": "R-8",
      "test": "origin::tests::an_already_done_refusal_names_who_when_and_from_where",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-028",
      "requirement": "R-9",
      "test": "origin::tests::the_activity_entry_and_the_event_carry_the_origin",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-029",
      "requirement": "R-1",
      "test": "releases::tests::the_stage_that_tags_holds_a_merged_item_that_would_carry",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-029",
      "requirement": "R-1",
      "test": "releases::tests::the_stage_that_ships_holds_a_merged_item_that_would_carry",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-029",
      "requirement": "R-1",
      "test": "local_mode::release_promote_names_the_merged_item_and_what_it_lacks",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-029",
      "requirement": "R-2",
      "test": "releases::tests::an_unfinished_item_is_still_carried_by_the_cut",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-029",
      "requirement": "R-3",
      "test": "doctor::tests::doctor_names_an_item_a_shipped_release_left_unfinished",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-029",
      "requirement": "R-3",
      "test": "doctor::tests::doctor_is_quiet_about_a_carried_item",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-029",
      "requirement": "R-4",
      "test": "doctor::tests::doctor_names_a_release_item_missing_from_the_running_sprint",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-029",
      "requirement": "R-4",
      "test": "doctor::tests::doctor_is_quiet_when_no_sprint_runs",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-029",
      "requirement": "R-5",
      "test": "sprints::tests::planning_into_a_release_names_items_outside_the_running_sprint",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-029",
      "requirement": "R-5",
      "test": "local_mode::release_plan_says_which_items_are_in_no_sprint",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-029",
      "requirement": "R-6",
      "test": "skill::tests::skill_plans_release_items_into_the_running_sprint",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-030",
      "requirement": "R-1",
      "test": "local_mode::board_json_lists_states_and_items",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-030",
      "requirement": "R-1",
      "test": "local_mode::every_read_command_prints_json_with_the_flag",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-031",
      "requirement": "R-1",
      "test": "releases::tests::send_back_returns_a_promoted_release_to_its_first_stage_and_records_the_item",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-031",
      "requirement": "R-1",
      "test": "local_mode::moving_an_item_into_a_promoted_release_sends_it_back_to_candidate",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-031",
      "requirement": "R-2",
      "test": "releases::tests::send_back_leaves_a_candidate_a_shipped_release_and_a_release_without_a_stage",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-031",
      "requirement": "R-3",
      "test": "releases::tests::a_tagged_unshipped_release_refuses_a_merge",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-031",
      "requirement": "R-3",
      "test": "local_mode::moving_an_item_into_a_tagged_release_is_refused_before_merging",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-031",
      "requirement": "R-4",
      "test": "releases::tests::the_plan_of_a_returned_release_names_the_item_and_the_steps",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-031",
      "requirement": "R-4",
      "test": "releases::tests::returned_steps_follow_the_projects_stages",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-031",
      "requirement": "R-4",
      "test": "web::release_returned_banner",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-031",
      "requirement": "R-5",
      "test": "releases::tests::notes_list_the_items_they_do_not_mention",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-031",
      "requirement": "R-5",
      "test": "releases::tests::an_item_code_inside_a_longer_code_is_not_mentioned",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-031",
      "requirement": "R-5",
      "test": "web::release_notes_section_lists_unmentioned_items",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-031",
      "requirement": "R-6",
      "test": "gates::tests::a_pass_carries_over_a_docs_only_change",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-031",
      "requirement": "R-6",
      "test": "gates::tests::a_pass_does_not_carry_over_a_code_change",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-031",
      "requirement": "R-6",
      "test": "gates::tests::a_failed_result_never_carries_over",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-031",
      "requirement": "R-6",
      "test": "local_mode::gate_passed_names_the_earlier_commit_it_carries_from",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-031",
      "requirement": "R-7",
      "test": "releases::tests::a_returned_release_needs_main_and_a_push_before_the_cut_whatever_its_stages_say",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-031",
      "requirement": "R-8",
      "test": "releases::tests::saving_notes_moves_main_that_holds_the_release",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-031",
      "requirement": "R-8",
      "test": "releases::tests::saving_notes_does_not_send_the_release_back",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-031",
      "requirement": "R-9",
      "test": "skill::tests::skill_reports_a_release_sent_back_and_confirms_no_stage",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-032",
      "requirement": "R-1",
      "test": "origin::tests::loopback_names_are_answered_on_any_port",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-032",
      "requirement": "R-1",
      "test": "origin::a_published_port_serves_the_page",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-032",
      "requirement": "R-2",
      "test": "origin::tests::a_foreign_name_is_still_refused_on_the_bound_port",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-033",
      "requirement": "R-1",
      "test": "the_review_queue_withholds_docs_folded_until_documents_are_built",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "DEF-033",
      "requirement": "R-2",
      "test": "docsbuilt::tests::board_docs_repository_docs_and_docs_tasks_are_each_needed",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-033",
      "requirement": "R-2",
      "test": "docsbuilt::tests::repository_docs_are_read_from_the_affects_docs_section_only",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-033",
      "requirement": "R-2",
      "test": "docsbuilt::tests::a_task_writes_docs_when_it_names_a_listed_document",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-033",
      "requirement": "R-3",
      "test": "docsbuilt::tests::an_item_with_no_documents_is_offered_the_signoff_once_its_tasks_are_done",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-033",
      "requirement": "R-3",
      "test": "the_review_queue_says_an_item_changes_no_documents",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "DEF-033",
      "requirement": "R-4",
      "test": "readiness::tests::next_gate_holds_docs_folded_and_names_the_unbuilt_documents",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-033",
      "requirement": "R-4",
      "test": "signing_off_docs_folded_before_the_documents_are_built_is_refused",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "DEF-033",
      "requirement": "R-4",
      "test": "local_mode::check_names_the_documents_still_unbuilt",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-033",
      "requirement": "R-5",
      "test": "docsbuilt::tests::unreadable_repository_docs_hold_the_signoff_and_say_why",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-033",
      "requirement": "R-6",
      "test": "an_early_docs_folded_signoff_stays_recorded_and_counted",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "DEF-033",
      "requirement": "R-7",
      "test": "review::perf::review_on_a_board_with_many_commits_and_doc_refs",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/review.rs"
      ]
    },
    {
      "code": "DEF-035",
      "requirement": "R-1",
      "test": "git::tests::the_baseline_is_the_newest_of_commits_made_in_the_same_second",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-035",
      "requirement": "R-1",
      "test": "readiness::tests::docs_updated_gate",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-035",
      "requirement": "R-2",
      "test": "git::tests::doc_history_agrees_with_the_single_walk_on_same_second_commits",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-036",
      "requirement": "R-1",
      "test": "releases::tests::notes_are_read_at_the_path_they_were_written_to_after_the_path_changes",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-036",
      "requirement": "R-1",
      "test": "release_notes_survive_a_notes_path_change",
      "state": "green",
      "found": true,
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "DEF-036",
      "requirement": "R-2",
      "test": "releases::tests::a_shipped_release_is_read_at_its_tag_then_main",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-036",
      "requirement": "R-3",
      "test": "releases::tests::a_release_with_no_recorded_path_is_found_at_an_earlier_configured_path",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-036",
      "requirement": "R-4",
      "test": "releases::tests::missing_notes_name_every_path_tried",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-037",
      "requirement": "R-1",
      "test": "docdrift::tests::a_bare_since_date_starts_at_the_start_of_that_day",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-037",
      "requirement": "R-1",
      "test": "docdrift::tests::item_changes_come_from_commits_that_reference_the_item",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-038",
      "requirement": "R-1",
      "test": "doctor::tests::a_recorded_gate_result_is_not_a_stray_folder",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-039",
      "requirement": "R-1",
      "test": "web::texts_to_check",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-039",
      "requirement": "R-1",
      "test": "review::tests::the_review_entry_lists_only_the_texts_left_and_what_claude_settled",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-039",
      "requirement": "R-1",
      "test": "the_review_entry_lists_the_texts_to_check_when_docs_folded_is_offered",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "DEF-039",
      "requirement": "R-2",
      "test": "prepared::tests::claude_settling_a_text_records_which_by_whom_and_at_which_revision",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-039",
      "requirement": "R-2",
      "test": "prepared::tests::a_text_not_flagged_cannot_be_settled",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-039",
      "requirement": "R-2",
      "test": "prepared::tests::a_settlement_stops_covering_a_flag_when_a_new_commit_names_it",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-039",
      "requirement": "R-2",
      "test": "signing_off_docs_folded_takes_the_texts_claude_settled",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "DEF-039",
      "requirement": "R-2",
      "test": "models::tests::a_checked_text_records_who_settled_it_and_at_which_revision",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-040",
      "requirement": "R-1",
      "test": "web::manual_tests",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-040",
      "requirement": "R-2",
      "test": "a_manual_result_recorded_from_the_monitor_matches_kanbanr_tests_record",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-040",
      "requirement": "R-2",
      "test": "write::tests::a_manual_result_from_claude_is_refused",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-040",
      "requirement": "R-2",
      "test": "prepared::tests::a_manual_result_stated_in_conversation_is_prepared_and_confirmed_by_the_person",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-040",
      "requirement": "R-2",
      "test": "evidence::tests::capture_never_records_a_manual_test",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-041",
      "requirement": "R-1",
      "test": "readiness::tests::a_working_stage_waits_for_the_sprint_to_start",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-041",
      "requirement": "R-1",
      "test": "tests::a_first_move_waits_for_a_started_sprint",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "DEF-041",
      "requirement": "R-2",
      "test": "sprints::tests::a_sprint_before_its_start_date_is_planned",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-041",
      "requirement": "R-2",
      "test": "sprints::tests::starting_a_sprint_before_its_first_day_starts_it_today",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-041",
      "requirement": "R-2",
      "test": "doctor::tests::a_sprint_started_before_its_first_day_is_reported",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-041",
      "requirement": "R-2",
      "test": "dispatch::tests::the_sprint_list_reports_a_future_sprint_as_planned",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-041",
      "requirement": "R-3",
      "test": "sprints::tests::a_sprint_can_start_today",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-041",
      "requirement": "R-3",
      "test": "SkillTests.the_skill_recommends_a_sprint_starting_today",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-042",
      "requirement": "R-1",
      "test": "local_mode::setup_with_sprints_and_releases_on_leaves_the_git_model_on",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-042",
      "requirement": "R-1",
      "test": "config::tests::the_first_cadence_choice_turns_the_git_model_on",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-042",
      "requirement": "R-1",
      "test": "dispatch::tests::applying_a_process_keeps_the_git_model_on",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-042",
      "requirement": "R-2",
      "test": "config::tests::every_built_in_path_reaches_the_integrate_stage",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-043",
      "requirement": "R-1",
      "test": "releases::tests::a_test_checked_after_push_does_not_hold_main_but_holds_the_cut",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-043",
      "requirement": "R-1",
      "test": "releasegates::tests::a_checked_at_value_names_its_stage",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-043",
      "requirement": "R-1",
      "test": "readiness::tests::a_test_checked_later_does_not_hold_the_items_gate",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-043",
      "requirement": "R-1",
      "test": "store::tests::a_checked_at_value_must_name_a_release_stage",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-043",
      "requirement": "R-2",
      "test": "readiness::tests::an_override_from_claude_waits_for_ratification_and_holds_the_cut",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-043",
      "requirement": "R-2",
      "test": "local_mode::an_override_inside_a_claude_session_records_its_origin",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-043",
      "requirement": "R-3",
      "test": "releases::tests::the_cut_is_refused_for_an_item_with_an_unrun_test_unless_the_person_accepts_it",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-044",
      "requirement": "R-1",
      "test": "releases::tests::candidate_fills_the_changelog_section",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-044",
      "requirement": "R-1",
      "test": "releaseprep::tests::a_changelog_section_is_found_filled_and_bounded",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-044",
      "requirement": "R-2",
      "test": "releases::tests::candidate_reports_an_empty_changelog_section",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-044",
      "requirement": "R-3",
      "test": "local_mode::release_notes_and_the_changelog_section_are_updated_together",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-045",
      "requirement": "R-1",
      "test": "local_mode::the_moves_next_step_names_git_forward_for_claude_not_the_person",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-045",
      "requirement": "R-1",
      "test": "local_mode::a_forward_that_conflicts_changes_nothing",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-045",
      "requirement": "R-1",
      "test": "skill::tests::skill_has_claude_bring_a_release_fix_forward",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-046",
      "requirement": "R-1",
      "test": "readiness::tests::docs_folded_is_not_offered_while_tasks_are_open_or_docs_unchanged",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-046",
      "requirement": "R-1",
      "test": "docsbuilt::tests::board_docs_linked_under_affects_docs_are_read",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-046",
      "requirement": "R-1",
      "test": "docsbuilt::tests::every_open_task_holds_the_signoff",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-046",
      "requirement": "R-1",
      "test": "tests::signing_off_docs_folded_before_the_documents_are_built_is_refused",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "DEF-046",
      "requirement": "R-1",
      "test": "docsbuilt::tests::board_docs_repository_docs_and_docs_tasks_are_each_needed",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-046",
      "requirement": "R-2",
      "test": "readiness::tests::a_docs_folded_signoff_lapses_when_the_branch_moves_on",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-046",
      "requirement": "R-2",
      "test": "gitmodel::tests::a_move_after_the_branch_moves_on_needs_docs_folded_again",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-046",
      "requirement": "R-2",
      "test": "tests::the_review_queue_says_why_docs_folded_lapsed",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "DEF-046",
      "requirement": "R-2",
      "test": "models::tests::branch_heads_round_trip_and_stay_absent_when_empty",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-047",
      "requirement": "R-1",
      "test": "readiness::tests::docs_updated_reads_board_docs_linked_under_affects_docs",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-047",
      "requirement": "R-1",
      "test": "docsbuilt::tests::docs_to_change_drops_read_only_links",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-047",
      "requirement": "R-1",
      "test": "readiness::tests::a_linked_doc_not_on_the_board_is_an_error",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-047",
      "requirement": "R-1",
      "test": "doctor::tests::an_item_that_links_docs_is_not_told_it_names_none",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-047",
      "requirement": "R-1",
      "test": "readiness::tests::docs_updated_gate",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-048",
      "requirement": "R-1",
      "test": "releases::tests::promote_fetches_and_works_offline",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-049",
      "requirement": "R-1",
      "test": "releases::tests::a_cut_release_reads_as_tagged_until_its_tag_workflow_passes",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-049",
      "requirement": "R-1",
      "test": "releases::tests::a_tag_stage_that_is_last_waits_only_when_a_gate_judges_the_tag",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-049",
      "requirement": "R-1",
      "test": "releases::tests::a_passed_result_from_before_the_tag_or_for_another_commit_does_not_ship",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-049",
      "requirement": "R-1",
      "test": "releases::tests::the_awaiting_plan_ships_by_promote_when_the_result_is_passed",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-049",
      "requirement": "R-2",
      "test": "releases::tests::a_failed_tag_workflow_keeps_the_release_tagged_and_names_a_patch",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-050",
      "requirement": "R-1",
      "test": "docdrift::tests::an_edit_to_a_flagged_text_leaves_the_flag_open_and_is_shown",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-050",
      "requirement": "R-1",
      "test": "docdrift::tests::a_text_written_after_the_change_is_not_flagged",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-050",
      "requirement": "R-1",
      "test": "docdrift::tests::a_move_between_status_folders_is_not_an_edit",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-050",
      "requirement": "R-1",
      "test": "docdrift::tests::unreadable_history_falls_back_to_the_old_rule",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-050",
      "requirement": "R-1",
      "test": "prepared::tests::a_settlement_covers_the_edits_it_saw_and_a_later_edit_reopens_the_flag",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-050",
      "requirement": "R-1",
      "test": "prepared::tests::a_settlement_made_before_this_version_covers_a_flag_with_no_edits",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-050",
      "requirement": "R-1",
      "test": "models::tests::a_checked_text_records_the_edits_it_rested_on",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-050",
      "requirement": "R-1",
      "test": "web::drift_edits_shown",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-050",
      "requirement": "R-2",
      "test": "write::tests::claude_is_refused_an_edit_to_another_items_approved_spec",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-050",
      "requirement": "R-2",
      "test": "write::tests::an_edit_to_the_current_items_own_spec_or_an_unapproved_items_spec_is_allowed",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-050",
      "requirement": "R-2",
      "test": "write::tests::with_no_current_item_no_spec_edit_is_refused",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-051",
      "requirement": "R-1",
      "test": "local_mode::git_tidy_deletes_merged_branches_after_one_confirmation_and_keeps_unmerged_ones",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-051",
      "requirement": "R-1",
      "test": "gitdrift::tests::tidy_lists_finished_merged_item_branches_and_merged_agent_branches_only",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-051",
      "requirement": "R-1",
      "test": "coderepo::tests::delete_merged_branch_refuses_an_unmerged_or_checked_out_branch",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-051",
      "requirement": "R-1",
      "test": "local_mode::sprint_close_says_when_merged_branches_can_go",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-051",
      "requirement": "R-2",
      "test": "agentscope::tests::revoking_a_scope_deletes_its_merged_agent_branch",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-051",
      "requirement": "R-2",
      "test": "agentscope::tests::revoking_a_scope_keeps_an_unmerged_agent_branch",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-051",
      "requirement": "R-2",
      "test": "agentscope::tests::claim_records_the_agent_branch_only_for_a_worktree_agent_name",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-052",
      "requirement": "R-1",
      "test": "release_plan_route_matches_promote",
      "state": "red",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "DEF-052",
      "requirement": "R-1",
      "test": "monitor_promote_matches_cli",
      "state": "red",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "DEF-052",
      "requirement": "R-1",
      "test": "release_notes_route_reads_and_saves_with_the_daemons_repository",
      "state": "red",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "DEF-052",
      "requirement": "R-2",
      "test": "ci_local: every step is classified and every vars value has a local stand-in",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "DEF-053",
      "requirement": "R-1",
      "test": "boardreadme::tests::readme_leads_with_the_project_and_links_its_repository",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-053",
      "requirement": "R-2",
      "test": "local_mode::setup_records_the_code_folders_remote_as_the_repository",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-053",
      "requirement": "R-3",
      "test": "doctor::tests::doctor_names_a_project_with_no_repository",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-054",
      "requirement": "R-1",
      "test": "git_model_override_waits_for_ratification",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/gitmodel.rs"
      ]
    },
    {
      "code": "DEF-054",
      "requirement": "R-1",
      "test": "git_model_move_records_its_origin",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/gitmodel.rs"
      ]
    },
    {
      "code": "DEF-055",
      "requirement": "R-1",
      "test": "signoff_docs_folded_reads_the_code_repository",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-055",
      "requirement": "R-1",
      "test": "delegated_docs_folded_is_taken_under_its_delegation",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-055",
      "requirement": "R-1",
      "test": "prepare_text_check_reads_the_code_repository",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-056",
      "requirement": "R-1",
      "test": "skill::tests::the_first_release_proposes_release_prepare_and_the_pipeline",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-056",
      "requirement": "R-1",
      "test": "releases::tests::the_first_release_names_the_release_files_and_the_pipeline_claude_prepares",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-056",
      "requirement": "R-1",
      "test": "local_mode::release_add_says_what_the_first_release_still_needs",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-056",
      "requirement": "R-2",
      "test": "skill::tests::an_override_follows_a_fresh_check",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-056",
      "requirement": "R-2",
      "test": "tests::an_override_the_gate_did_not_need_is_not_recorded",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "DEF-056",
      "requirement": "R-3",
      "test": "skill::tests::a_chore_claude_files_asks_the_once_only_questions",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-057",
      "requirement": "R-1",
      "test": "releases::tests::release_plan_offers_candidate_again_after_prepare_changes",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-057",
      "requirement": "R-1",
      "test": "web::the_releases_page_offers_promote_to_candidate_again",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-058",
      "requirement": "R-1",
      "test": "build_stamp::build_in_a_worktree_stamps_the_moved_head",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-059",
      "requirement": "R-1",
      "test": "branch_facts_counts_a_forwarded_sprint_as_shipped",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/coderepo.rs"
      ]
    },
    {
      "code": "DEF-059",
      "requirement": "R-1",
      "test": "release_base_skips_a_closed_sprint_whose_work_shipped",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/gitmodel.rs"
      ]
    },
    {
      "code": "DEF-059",
      "requirement": "R-2",
      "test": "release_base_keeps_a_closed_sprint_with_unshipped_work",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/gitmodel.rs"
      ]
    },
    {
      "code": "DEF-060",
      "requirement": "R-1",
      "test": "local_mode::granted_delegation_offers_its_permission_rule",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-060",
      "requirement": "R-1",
      "test": "claude::tests::permission_rules_follow_the_delegations_in_force_in_delegated_mode",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-060",
      "requirement": "R-1",
      "test": "claude::tests::a_rule_is_added_to_settings_local_without_touching_the_rest",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-060",
      "requirement": "R-1",
      "test": "decisions::tests::the_view_names_each_granted_delegations_permission_rules_and_whether_they_are_allowed",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-060",
      "requirement": "R-1",
      "test": "web::check_review_page_names_the_permission_rule_of_a_granted_delegation",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-060",
      "requirement": "R-1",
      "test": "skill::tests::skill_offers_the_permission_rule_for_a_granted_delegation",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-061",
      "requirement": "R-1",
      "test": "evidence::tests::capture_reads_vitest5_lines_with_durations",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-061",
      "requirement": "R-2",
      "test": "evidence::tests::pytest_verbose_lines_are_read_as_node_ids",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-061",
      "requirement": "R-3",
      "test": "evidence::tests::playwright_list_lines_are_read_as_file_and_titles",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-062",
      "requirement": "R-1",
      "test": "gates_route_records_what_the_page_posts",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-062",
      "requirement": "R-1",
      "test": "a_manual_result_is_kept_with_who_when_and_the_note",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/manual.rs"
      ]
    },
    {
      "code": "DEF-062",
      "requirement": "R-1",
      "test": "the_guard_resolves_tmpdir_and_names_where_an_agent_may_work",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-cli/src/main.rs"
      ]
    },
    {
      "code": "DEF-062",
      "requirement": "R-1",
      "test": "the_guard_still_refuses_a_real_board_for_an_agent",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-cli/src/main.rs"
      ]
    },
    {
      "code": "DEF-062",
      "requirement": "R-2",
      "test": "an_atomic_write_still_fires_a_change_event",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-server/src/watcher.rs"
      ]
    },
    {
      "code": "DEF-062",
      "requirement": "R-2",
      "test": "a_board_under_a_linked_folder_still_fires_a_change_event",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-server/src/watcher.rs"
      ]
    },
    {
      "code": "DEF-063",
      "requirement": "R-1",
      "test": "coderepo::tests::work_since_counts_only_a_branchs_own_non_merge_commits",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-063",
      "requirement": "R-1",
      "test": "gitmodel::tests::line_branches_names_main_integration_sprints_and_releases_that_exist",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-063",
      "requirement": "R-1",
      "test": "agentscope::tests::a_catch_up_merge_is_not_agent_work_ahead_of_the_board",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-063",
      "requirement": "R-2",
      "test": "coderepo::tests::work_since_counts_only_a_branchs_own_non_merge_commits",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-063",
      "requirement": "R-2",
      "test": "agentscope::tests::a_catch_up_merge_is_not_agent_work_ahead_of_the_board",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-063",
      "requirement": "R-3",
      "test": "agentscope::tests::a_catch_up_merge_is_not_agent_work_ahead_of_the_board",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-063",
      "requirement": "R-3",
      "test": "local_mode::scope_drift_ignores_a_sprint_catch_up_merge",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-063",
      "requirement": "R-3",
      "test": "local_mode::the_stop_hook_does_not_block_a_session_over_a_catch_up_merge",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-064",
      "requirement": "R-1",
      "test": "origin::tests::a_ratification_after_a_second_override_at_the_same_revision_is_not_a_repeat",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-064",
      "requirement": "R-1",
      "test": "origin::tests::ratifying_a_second_override_at_a_ratified_revision_records_it_and_leaves_the_queue",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-064",
      "requirement": "R-1",
      "test": "local_mode::a_second_override_at_a_ratified_revision_is_ratified_again_from_the_terminal",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-064",
      "requirement": "R-2",
      "test": "origin::tests::ratifying_a_second_override_at_a_ratified_revision_records_it_and_leaves_the_queue",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-064",
      "requirement": "R-2",
      "test": "origin::tests::a_second_identical_approval_records_nothing",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-064",
      "requirement": "R-3",
      "test": "web::review_blocked",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-065",
      "requirement": "R-1",
      "test": "claude::tests::the_docs_guard_judges_a_worktree_path_by_its_own_root",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-065",
      "requirement": "R-1",
      "test": "docs_guard_worktree::a_linked_worktree_is_judged_by_its_own_root",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-065",
      "requirement": "R-2",
      "test": "docs_guard_worktree::a_linked_worktree_is_judged_by_its_own_root",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-065",
      "requirement": "R-3",
      "test": "claude::tests::the_docs_guard_judges_a_worktree_path_by_its_own_root",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-065",
      "requirement": "R-3",
      "test": "docs_guard_worktree::a_linked_worktree_is_judged_by_its_own_root",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-065",
      "requirement": "R-4",
      "test": "local_mode::the_git_guard_leaves_a_scratch_repository_under_temp_alone",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-066",
      "requirement": "R-1",
      "test": "position::tests::shared_file_cases_match",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-066",
      "requirement": "R-1",
      "test": "position::tests::shared_file_covers_required_cases",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-066",
      "requirement": "R-1",
      "test": "position::tests::shared_file_is_katalogrs_copy",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-066",
      "requirement": "R-2",
      "test": "position::tests::crlf_checkout_is_clean",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-066",
      "requirement": "R-2",
      "test": "position::tests::real_edit_in_a_crlf_checkout_has_the_stored_id",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-066",
      "requirement": "R-2",
      "test": "position::tests::binary_with_crlf_is_not_converted",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-066",
      "requirement": "R-2",
      "test": "position::tests::crlf_in_the_index_is_not_normalised",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-066",
      "requirement": "R-2",
      "test": "position::tests::repository_form_ids_match_what_git_add_stores",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-066",
      "requirement": "R-2",
      "test": "position::tests::safecrlf_does_not_fail_a_read",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-066",
      "requirement": "R-2",
      "test": "repoform::tests::driver_filters_are_not_run",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-066",
      "requirement": "R-2",
      "test": "repoform::tests::identity_without_conversion",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-066",
      "requirement": "R-3",
      "test": "position::tests::read_at_serves_the_repository_form_of_a_crlf_file",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-066",
      "requirement": "R-3",
      "test": "views::tests::a_crlf_checkout_gives_the_lf_checkouts_view",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-066",
      "requirement": "R-4",
      "test": "position::tests::lf_checkout_ids_are_raw_bytes_ids",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-066",
      "requirement": "R-4",
      "test": "position::tests::an_lf_checkout_converts_nothing",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-066",
      "requirement": "R-4",
      "test": "position::tests::workers_do_not_change_the_position",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-066",
      "requirement": "R-5",
      "test": "position::tests::read_position_10k_files_within_budget",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-066",
      "requirement": "R-5",
      "test": "position::tests::read_position_10k_crlf_files_within_budget",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-067",
      "requirement": "R-1",
      "test": "scm::tests::the_setup_commit_lands_on_the_default_branch_once",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-067",
      "requirement": "R-1",
      "test": "coderepo::tests::setup_is_pending_until_the_marker_is_committed",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-067",
      "requirement": "R-1",
      "test": "local_mode::setup_commits_its_marker_in_a_repository_with_history",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-067",
      "requirement": "R-2",
      "test": "scm::tests::the_setup_window_takes_only_the_setup_files",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-067",
      "requirement": "R-2",
      "test": "local_mode::setup_commits_its_marker_in_a_repository_with_history",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-067",
      "requirement": "R-3",
      "test": "scm::tests::the_setup_commit_lands_on_the_default_branch_once",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-067",
      "requirement": "R-3",
      "test": "local_mode::setup_commits_its_marker_in_a_repository_with_history",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-068",
      "requirement": "R-1",
      "test": "evidence::tests::unittest_verbose_lines_are_read_as_dotted_names",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-068",
      "requirement": "R-1",
      "test": "local_mode::capture_reads_unittest_and_says_when_a_run_reads_nothing",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-068",
      "requirement": "R-2",
      "test": "evidence::tests::a_test_run_capture_cannot_read_is_named",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-068",
      "requirement": "R-2",
      "test": "local_mode::capture_reads_unittest_and_says_when_a_run_reads_nothing",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-069",
      "requirement": "R-1",
      "test": "doctor::tests::a_chore_is_judged_by_its_own_path",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-069",
      "requirement": "R-1",
      "test": "config::tests::gate_for_kind_strips_what_the_path_leaves_out",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-069",
      "requirement": "R-2",
      "test": "doctor::tests::a_feature_at_the_build_stage_still_needs_its_design",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-069",
      "requirement": "R-2",
      "test": "doctor::tests::a_chore_is_judged_by_its_own_path",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-073",
      "requirement": "R-1",
      "test": "skill::tests::skill_keeps_walkthrough_tests_to_what_a_runbook_can_observe",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-073",
      "requirement": "R-2",
      "test": "skill::tests::skill_keeps_the_kind_and_name_of_a_test_the_person_named",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-073",
      "requirement": "R-3",
      "test": "skill::tests::skill_settles_test_names_in_runner_form_before_approval",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-074",
      "requirement": "R-1",
      "test": "doctor::tests::a_doc_folded_before_the_move_does_not_warn_after_it",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-074",
      "requirement": "R-1",
      "test": "doctor::tests::a_doc_not_folded_before_the_move_still_warns_after_it",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-074",
      "requirement": "R-1",
      "test": "readiness::tests::the_passed_gate_measures_docs_from_the_stage_the_item_left",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-074",
      "requirement": "R-1",
      "test": "models::tests::entered_previous_status_is_the_entry_into_the_stage_it_left",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-074",
      "requirement": "R-2",
      "test": "readiness::tests::docs_updated_gate",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-074",
      "requirement": "R-2",
      "test": "readiness::tests::docs_updated_reads_board_docs_linked_under_affects_docs",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-074",
      "requirement": "R-2",
      "test": "readiness::tests::the_passed_gate_measures_docs_from_the_stage_the_item_left",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-083",
      "requirement": "R-1",
      "test": "claude::tests::a_block_only_change_leaves_the_authors_text_alone",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-083",
      "requirement": "R-1",
      "test": "scm::tests::a_block_refresh_lands_on_the_default_branch",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-083",
      "requirement": "R-1",
      "test": "coderepo::tests::a_block_refresh_is_read_from_the_index_and_the_tree",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-083",
      "requirement": "R-1",
      "test": "local_mode::the_charter_agreed_after_setup_commits_its_block_on_main",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-083",
      "requirement": "R-2",
      "test": "scm::tests::a_block_refresh_takes_only_claude_md",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-083",
      "requirement": "R-2",
      "test": "local_mode::the_charter_agreed_after_setup_commits_its_block_on_main",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-083",
      "requirement": "R-3",
      "test": "skill::tests::skill_commits_a_refreshed_block_on_its_own",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-084",
      "requirement": "R-1",
      "test": "skill::tests::skill_asks_the_styling_approach_even_when_the_look_is_given",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-084",
      "requirement": "R-2",
      "test": "skill::tests::skill_has_build_agents_format_and_lint_before_each_commit",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-084",
      "requirement": "R-3",
      "test": "skill::tests::skill_reads_the_queue_before_saying_what_waits",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-084",
      "requirement": "R-4",
      "test": "skill::tests::skill_links_pages_with_the_project_prefix",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-084",
      "requirement": "R-5",
      "test": "skill::tests::skill_names_no_kanbanr_command_as_a_test",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-094",
      "requirement": "R-1",
      "test": "project::tests::the_fence_check_ignores_the_windows_verbatim_prefix",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-094",
      "requirement": "R-2",
      "test": "cli_view_prints_warnings_on_stderr_and_in_json",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DOC-001",
      "requirement": "R-4",
      "test": "docs.yml build: Every page is in the table of contents",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "DOC-006",
      "requirement": "R-3",
      "test": "docs.yml build: the book builds with the changed pages",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "DOC-007",
      "requirement": "R-1",
      "test": "test_guides::PipelineTests::every_guide_with_releases_links_the_pipeline_page",
      "state": "green",
      "found": false,
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "DOC-007",
      "requirement": "R-2",
      "test": "test_guides::PipelineTests::the_pipeline_page_covers_each_topic",
      "state": "green",
      "found": false,
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "DOC-007",
      "requirement": "R-3",
      "test": "test_guides::WordingTests::no_guide_names_a_host",
      "state": "green",
      "found": false,
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "DOC-007",
      "requirement": "R-4",
      "test": "test_guides::ExampleTests::first_item_prompts_describe_a_person",
      "state": "green",
      "found": false,
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "DOC-007",
      "requirement": "R-4",
      "test": "test_guides::ExampleTests::every_with_claude_guide_explains_the_interface_question",
      "state": "green",
      "found": false,
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "DOC-007",
      "requirement": "R-5",
      "test": "test_guides::SkillTests::the_skill_asks_the_interface_question",
      "state": "green",
      "found": false,
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "DOC-007",
      "requirement": "R-6",
      "test": "test_guides::SkillTests::the_skill_designs_a_pipeline_in_the_guides_order",
      "state": "green",
      "found": false,
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "DOC-007",
      "requirement": "R-7",
      "test": "ci::workflows/Every page is in the table of contents",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "DOC-007",
      "requirement": "R-7",
      "test": "test_guides::PipelineTests::the_index_and_summary_list_the_pipeline_page",
      "state": "green",
      "found": false,
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "DOC-008",
      "requirement": "R-1",
      "test": "SkillTests.the_skill_asks_about_style_before_a_screen",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DOC-008",
      "requirement": "R-1",
      "test": "ExampleTests.every_with_claude_guide_explains_the_style_question",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DOC-008",
      "requirement": "R-2",
      "test": "PipelineTests.every_release_path_records_ci_before_the_cut",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DOC-008",
      "requirement": "R-2",
      "test": "SkillTests.the_skill_hands_no_write_command_for_a_decision",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DOC-008",
      "requirement": "R-2",
      "test": "SkillTests.the_skill_keeps_remote_ci_on_the_release",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DOC-008",
      "requirement": "R-3",
      "test": "PipelineTests.the_pipeline_page_covers_each_topic",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DOC-008",
      "requirement": "R-3",
      "test": "PipelineTests.no_guide_prescribes_a_single_job",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DOC-008",
      "requirement": "R-3",
      "test": "SkillTests.the_skill_proposes_a_staged_pipeline",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DOC-009",
      "requirement": "R-1",
      "test": "SkillTests.the_skill_recommends_agile_first",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DOC-009",
      "requirement": "R-1",
      "test": "ExampleTests.every_guide_index_names_agile_first",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DOC-009",
      "requirement": "R-2",
      "test": "ExampleTests.every_release_guide_says_a_patch_starts_as_a_candidate",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DOC-010",
      "requirement": "R-1",
      "test": "ProcessTests.every_guide_states_the_chore_path_its_preset_has",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DOC-010",
      "requirement": "R-1",
      "test": "ProcessTests.the_agile_chore_merges_at_review_after_docs_folded",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DOC-010",
      "requirement": "R-2",
      "test": "ProcessTests.every_sprint_guide_says_a_manual_check_comes_before_docs_folded",
      "state": "green",
      "found": false,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DOC-010",
      "requirement": "R-3",
      "test": "ProcessTests.every_sprint_guide_says_a_granted_delegation_waits_for_the_mode",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-052",
      "requirement": "R-2",
      "test": "cli_check_file_holds_a_contribution_to_the_same_bar",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-053",
      "requirement": "R-1",
      "test": "report::tests::moves_are_recorded_and_counted",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-053",
      "requirement": "R-2",
      "test": "report::tests::cycle_time_spans_the_first_active_move_to_the_last_terminal_one",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-053",
      "requirement": "R-3",
      "test": "report::tests::a_defect_escapes_when_the_work_it_came_from_was_already_done",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-053",
      "requirement": "R-3",
      "test": "cli_capture_report_and_defect_escape",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-053",
      "requirement": "R-4",
      "test": "tests::test_output_is_read_from_the_formats_a_run_actually_prints",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/evidence.rs"
      ]
    },
    {
      "code": "FEAT-053",
      "requirement": "R-4",
      "test": "cli_capture_report_and_defect_escape",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-053",
      "requirement": "R-5",
      "test": "cli_capture_report_and_defect_escape",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-053",
      "requirement": "R-6",
      "test": "report::tests::coverage_counts_green_tests_and_flags_evidence_from_an_older_revision",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-053",
      "requirement": "R-8",
      "test": "hooks::tests::install_merges_into_existing_settings_keeping_order_and_other_hooks",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-054",
      "requirement": "R-1",
      "test": "retro::tests::the_numbers_come_from_the_board_and_nowhere_else",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-054",
      "requirement": "R-2",
      "test": "retro::tests::scope_growth_counts_only_what_items_record",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-054",
      "requirement": "R-3",
      "test": "retro::tests::history_falls_back_to_the_activity_log",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-054",
      "requirement": "R-4",
      "test": "eventing::tests::finishing_the_last_item_completes_the_milestone",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-054",
      "requirement": "R-5",
      "test": "retro::tests::a_finished_wave_with_no_document_is_due",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-054",
      "requirement": "R-6",
      "test": "cli_retro_reports_facts_and_writes_a_document",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-055",
      "requirement": "R-1",
      "test": "lessons::tests::a_lesson_is_recorded_once_with_its_provenance",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-055",
      "requirement": "R-2",
      "test": "lessons::tests::confidence_decays_until_something_reaffirms_it",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-055",
      "requirement": "R-3",
      "test": "lessons::tests::contradiction_costs_more_than_affirmation",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-055",
      "requirement": "R-4",
      "test": "lessons::tests::a_lesson_below_the_threshold_retires_but_is_kept",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-055",
      "requirement": "R-5",
      "test": "lessons::tests::lessons_are_matched_to_the_item_about_to_be_worked_on",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-055",
      "requirement": "R-5",
      "test": "cli_lessons_are_captured_matched_and_can_be_contradicted",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-056",
      "requirement": "R-1",
      "test": "cli_git_guardrails_in_a_scratch_repo",
      "state": "red",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-056",
      "requirement": "R-1",
      "test": "scm::tests::references_are_read_at_whatever_level_the_author_wrote",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-056",
      "requirement": "R-2",
      "test": "scm::tests::the_escape_has_to_say_why",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-056",
      "requirement": "R-2",
      "test": "cli_git_guardrails_in_a_scratch_repo",
      "state": "red",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-056",
      "requirement": "R-3",
      "test": "scm::tests::commits_git_writes_itself_carry_no_reference",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-056",
      "requirement": "R-4",
      "test": "cli_git_guardrails_in_a_scratch_repo",
      "state": "red",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-056",
      "requirement": "R-5",
      "test": "scm::tests::branch_names_round_trip_to_the_item_they_belong_to",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-056",
      "requirement": "R-5",
      "test": "cli_git_guardrails_in_a_scratch_repo",
      "state": "red",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-056",
      "requirement": "R-6",
      "test": "cli_git_guardrails_in_a_scratch_repo",
      "state": "red",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-056",
      "requirement": "R-7",
      "test": "tests::the_commit_guard_recognizes_a_commit_and_reads_its_message",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-cli/src/main.rs"
      ]
    },
    {
      "code": "FEAT-056",
      "requirement": "R-8",
      "test": "scm::tests::hooks_install_without_clobbering_what_was_there",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-056",
      "requirement": "R-9",
      "test": "scm::tests::hooks_install_without_clobbering_what_was_there",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-057",
      "requirement": "R-1",
      "test": "adr::tests::a_decision_round_trips_with_its_front_matter_and_sections",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-057",
      "requirement": "R-2",
      "test": "adr::tests::superseding_writes_both_sides_and_names_what_rested_on_it",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-057",
      "requirement": "R-3",
      "test": "trace::tests::tracing_downward_reports_the_chain_and_its_gaps",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-057",
      "requirement": "R-3",
      "test": "cli_trace_and_why_follow_the_chain_in_both_directions",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-057",
      "requirement": "R-4",
      "test": "cli_trace_and_why_follow_the_chain_in_both_directions",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-057",
      "requirement": "R-5",
      "test": "scm::tests::a_trailer_may_name_a_document_or_a_decision",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-057",
      "requirement": "R-5",
      "test": "cli_trace_and_why_follow_the_chain_in_both_directions",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-057",
      "requirement": "R-6",
      "test": "adr::tests::superseding_writes_both_sides_and_names_what_rested_on_it",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-057",
      "requirement": "R-7",
      "test": "trace::tests::the_zachman_view_reports_the_columns_nothing_addresses",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-057",
      "requirement": "R-8",
      "test": "trace::tests::tracing_downward_reports_the_chain_and_its_gaps",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-058",
      "requirement": "R-1",
      "test": "cargo test --workspace",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-058",
      "requirement": "R-3",
      "test": "integration::image_boots_and_serves",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-059",
      "requirement": "R-1",
      "test": "cli_event_log_is_committed_with_the_change",
      "state": "red",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-059",
      "requirement": "R-2",
      "test": "cli_event_log_is_committed_with_the_change",
      "state": "red",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-060",
      "requirement": "R-1",
      "test": "retro::tests::planned_together_is_not_scope_growth",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-060",
      "requirement": "R-2",
      "test": "retro::tests::planned_together_is_not_scope_growth",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-060",
      "requirement": "R-2",
      "test": "retro::tests::scope_growth_counts_only_what_items_record",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-060",
      "requirement": "R-3",
      "test": "retro::tests::evidence_recorded_during_the_wave_still_counts",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-061",
      "requirement": "R-1",
      "test": "tests::auto_completion_records_the_move_like_any_other",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-061",
      "requirement": "R-2",
      "test": "tests::auto_completion_records_the_move_like_any_other",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-062",
      "requirement": "R-1",
      "test": "tests::durations_read_the_way_a_person_would_say_them",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-cli/src/main.rs"
      ]
    },
    {
      "code": "FEAT-062",
      "requirement": "R-2",
      "test": "tests::stale_evidence_is_summarised_rather_than_enumerated",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-cli/src/main.rs"
      ]
    },
    {
      "code": "FEAT-063",
      "requirement": "R-1",
      "test": "retro::tests::a_wave_the_board_never_watched_is_not_due",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-063",
      "requirement": "R-2",
      "test": "retro::tests::changelog_timestamps_are_reported_as_approximate",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-063",
      "requirement": "R-3",
      "test": "retro::tests::a_finished_wave_without_a_timestamp_says_so",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-064",
      "requirement": "R-1",
      "test": "retro::tests::a_waves_lessons_are_part_of_its_retrospective",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-064",
      "requirement": "R-1",
      "test": "cli_retro_reports_facts_and_writes_a_document",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-064",
      "requirement": "R-2",
      "test": "retro::tests::a_waves_lessons_are_part_of_its_retrospective",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-064",
      "requirement": "R-3",
      "test": "retro::tests::a_waves_lessons_are_part_of_its_retrospective",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-065",
      "requirement": "R-1",
      "test": "claude::tests::the_block_is_replaced_and_the_rest_of_the_file_is_left_alone",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-065",
      "requirement": "R-1",
      "test": "cli_claude_sync_and_the_docs_guard",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-065",
      "requirement": "R-2",
      "test": "cli_claude_sync_and_the_docs_guard",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-065",
      "requirement": "R-3",
      "test": "tests::the_docs_guard_allows_deliverables_and_stops_the_rest",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/claude.rs"
      ]
    },
    {
      "code": "FEAT-065",
      "requirement": "R-3",
      "test": "cli_claude_sync_and_the_docs_guard",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-065",
      "requirement": "R-4",
      "test": "tests::the_docs_guard_allows_deliverables_and_stops_the_rest",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/claude.rs"
      ]
    },
    {
      "code": "FEAT-065",
      "requirement": "R-5",
      "test": "tests::the_docs_guard_allows_deliverables_and_stops_the_rest",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/claude.rs"
      ]
    },
    {
      "code": "FEAT-066",
      "requirement": "R-1",
      "test": "activity::tests::a_day_file_holds_its_own_entries_and_nothing_is_trimmed",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-066",
      "requirement": "R-2",
      "test": "activity::tests::a_day_file_holds_its_own_entries_and_nothing_is_trimmed",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-066",
      "requirement": "R-3",
      "test": "activity::tests::reads_are_bounded_while_the_data_is_not",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-066",
      "requirement": "R-4",
      "test": "activity::tests::an_existing_single_file_log_is_split_by_the_dates_it_holds",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-066",
      "requirement": "R-5",
      "test": "retro::tests::a_period_older_than_the_log_is_named_as_such",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-067",
      "requirement": "R-1",
      "test": "daemon_reports_whether_it_accepts_writes",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-067",
      "requirement": "R-2",
      "test": "daemon_lists_what_is_waiting_for_agreement",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-067",
      "requirement": "R-3",
      "test": "approving_through_the_daemon_is_the_same_approval",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-067",
      "requirement": "R-4",
      "test": "approving_through_the_daemon_is_the_same_approval",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-067",
      "requirement": "R-5",
      "test": "approving_through_the_daemon_is_the_same_approval",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-068",
      "requirement": "R-1",
      "test": "doctor::tests::an_answered_escape_stops_warning",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-068",
      "requirement": "R-2",
      "test": "doctor::tests::an_answered_escape_stops_warning",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-068",
      "requirement": "R-3",
      "test": "doctor::tests::an_answered_escape_stops_warning",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-069",
      "requirement": "R-1",
      "test": "tests::an_approval_can_be_withdrawn_and_the_record_survives",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-069",
      "requirement": "R-2",
      "test": "tests::an_approval_can_be_withdrawn_and_the_record_survives",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-069",
      "requirement": "R-3",
      "test": "tests::an_approval_can_be_withdrawn_and_the_record_survives",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-069",
      "requirement": "R-4",
      "test": "tests::an_approval_can_be_withdrawn_and_the_record_survives",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-070",
      "requirement": "R-1",
      "test": "a_rebuilt_ui_is_served_without_restarting_the_daemon",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-070",
      "requirement": "R-2",
      "test": "a_rebuilt_ui_is_served_without_restarting_the_daemon",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-071",
      "requirement": "R-1",
      "test": "tests::status_change_moves_the_files",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-071",
      "requirement": "R-2",
      "test": "tests::a_board_with_status_folders_at_the_root_is_migrated_on_the_next_write",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-071",
      "requirement": "R-3",
      "test": "tests::a_board_with_status_folders_at_the_root_is_migrated_on_the_next_write",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-072",
      "requirement": "R-1",
      "test": "tests::a_board_newer_than_the_reader_is_refused_by_name",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-072",
      "requirement": "R-2",
      "test": "tests::a_board_newer_than_the_reader_is_refused_by_name",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-072",
      "requirement": "R-3",
      "test": "tests::a_board_newer_than_the_reader_is_refused_by_name",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-072",
      "requirement": "R-4",
      "test": "daemon_reports_the_schema_version_it_understands",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-075",
      "requirement": "R-1",
      "test": "tests::the_start_gate_fires_on_starting_work_and_not_on_parking",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-075",
      "requirement": "R-2",
      "test": "tests::the_start_gate_fires_on_starting_work_and_not_on_parking",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-075",
      "requirement": "R-3",
      "test": "tests::the_start_gate_fires_on_starting_work_and_not_on_parking",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-076",
      "requirement": "R-2",
      "test": "web: npm run check:ui (scripts/check-affordance.mjs)",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-077",
      "requirement": "R-1",
      "test": "tests::a_verdict_with_no_named_approver_is_refused",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-077",
      "requirement": "R-2",
      "test": "eventing::tests::a_withdrawn_approval_is_an_event",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-078",
      "requirement": "R-1",
      "test": "tests::the_review_queue_asks_only_where_agreement_still_matters",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-078",
      "requirement": "R-2",
      "test": "tests::the_review_queue_asks_only_where_agreement_still_matters",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-078",
      "requirement": "R-3",
      "test": "tests::the_review_queue_asks_only_where_agreement_still_matters",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-079",
      "requirement": "R-1",
      "test": "tests::a_path_segment_encodes_its_slashes",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-cli/src/main.rs"
      ]
    },
    {
      "code": "FEAT-079",
      "requirement": "R-2",
      "test": "tests::a_path_segment_encodes_its_slashes",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-cli/src/main.rs"
      ]
    },
    {
      "code": "FEAT-080",
      "requirement": "R-1",
      "test": "tests::agreement_after_the_work_is_recorded_as_a_different_verdict",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-080",
      "requirement": "R-2",
      "test": "tests::agreement_after_the_work_is_recorded_as_a_different_verdict",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-080",
      "requirement": "R-3",
      "test": "doctor::tests::an_unreconciled_bypass_outlives_the_terminal_gate",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-080",
      "requirement": "R-4",
      "test": "tests::agreement_after_the_work_is_recorded_as_a_different_verdict",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-080",
      "requirement": "R-5",
      "test": "tests::agreement_after_the_work_is_recorded_as_a_different_verdict",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-081",
      "requirement": "R-1",
      "test": "web: npm run check:ui asserts .btn and .chip do not share a background",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-081",
      "requirement": "R-3",
      "test": "web: npm run check:ui asserts .btn and .chip do not share a background",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-082",
      "requirement": "R-1",
      "test": "tests::the_guard_reads_only_a_real_message_flag",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-cli/src/main.rs"
      ]
    },
    {
      "code": "FEAT-082",
      "requirement": "R-2",
      "test": "tests::the_guard_reads_only_a_real_message_flag",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-cli/src/main.rs"
      ]
    },
    {
      "code": "FEAT-082",
      "requirement": "R-3",
      "test": "tests::the_guard_reads_only_a_real_message_flag",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-cli/src/main.rs"
      ]
    },
    {
      "code": "FEAT-083",
      "requirement": "R-1",
      "test": "web: npm run check:ui asserts no two app-shell links share a destination and a label",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-084",
      "requirement": "R-1",
      "test": "view_daemon::the_monitor_is_served_from_the_binary_with_no_ui_dir",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-084",
      "requirement": "R-2",
      "test": "view_daemon::the_monitor_is_served_from_the_binary_with_no_ui_dir",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-084",
      "requirement": "R-4",
      "test": "release.yml verify-install: the published one-liner installs and serves the monitor in a clean container",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-084",
      "requirement": "R-5",
      "test": "release.yml: the binary is checked to be large enough to hold the monitor and small enough for it to be compressed",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-085",
      "requirement": "R-1",
      "test": "local_mode::init_refuses_to_repoint_a_folder_that_already_has_a_board",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-085",
      "requirement": "R-2",
      "test": "local_mode::init_refuses_to_repoint_a_folder_that_already_has_a_board",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-085",
      "requirement": "R-3",
      "test": "local_mode::init_refuses_to_repoint_a_folder_that_already_has_a_board",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-086",
      "requirement": "R-1",
      "test": "tests::skipping_hooks_is_detected_as_a_flag_not_as_prose",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-cli/src/main.rs"
      ]
    },
    {
      "code": "FEAT-086",
      "requirement": "R-2",
      "test": "tests::skipping_hooks_is_detected_as_a_flag_not_as_prose",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-cli/src/main.rs"
      ]
    },
    {
      "code": "FEAT-087",
      "requirement": "R-1",
      "test": "release.yml verify-install: the published one-liner installs and serves the monitor in a clean container",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-088",
      "requirement": "R-1",
      "test": "self_update::tests::a_rebuilt_release_at_the_same_version_is_an_update",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-088",
      "requirement": "R-2",
      "test": "self_update::tests::a_rebuilt_release_at_the_same_version_is_an_update",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-088",
      "requirement": "R-3",
      "test": "self_update::tests::a_checksum_mismatch_aborts_and_leaves_the_binary_alone",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-088",
      "requirement": "R-4",
      "test": "self_update::tests::the_replacement_is_staged_beside_the_target_and_renamed",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-088",
      "requirement": "R-5",
      "test": "self_update::tests::nothing_checks_for_updates_unless_asked",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-088",
      "requirement": "R-7",
      "test": "release.yml: the binary names the commit it was built from, and is neither dirty nor unknown",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-088",
      "requirement": "R-8",
      "test": "self_update::tests::a_rebuilt_release_at_the_same_version_is_an_update",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-088",
      "requirement": "R-6",
      "test": "ci.yml: cargo tree -p kanbanr-cli -e normal -i rustls",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-089",
      "requirement": "R-1",
      "test": "self_update::tests::only_https_is_fetched_and_a_downgrade_redirect_is_refused",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-089",
      "requirement": "R-2",
      "test": "self_update::tests::only_https_is_fetched_and_a_downgrade_redirect_is_refused",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-089",
      "requirement": "R-3",
      "test": "self_update::tests::only_https_is_fetched_and_a_downgrade_redirect_is_refused",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-089",
      "requirement": "R-4",
      "test": "ci.yml installers: the scripts pin https on request and redirect",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-090",
      "requirement": "R-1",
      "test": "docs: every file under src is listed in SUMMARY.md, and every SUMMARY entry exists",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-090",
      "requirement": "R-2",
      "test": "docs: the split parts account for every line of the originals",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-090",
      "requirement": "R-4",
      "test": "web: npm run check:docs over docs/src",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-092",
      "requirement": "R-1",
      "test": "readme::the_readme_example_is_true",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/ears-classifier/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-093",
      "requirement": "R-1",
      "test": "tests::a_failed_batch_leaves_the_board_untouched",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-093",
      "requirement": "R-2",
      "test": "tests::a_failed_batch_leaves_the_board_untouched",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-094",
      "requirement": "R-1",
      "test": "scm::tests::the_guard_lets_a_merge_be_completed",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": [
        "api/crates/kanbanr-core/src/coderepo.rs"
      ]
    },
    {
      "code": "FEAT-096",
      "requirement": "R-1",
      "test": "web: npm run check:ui fails when styles.css uses an undefined token",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-097",
      "requirement": "R-1",
      "test": "tests::the_cross_project_board_shows_only_what_each_board_shows",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-098",
      "requirement": "R-1",
      "test": "tests::an_escaped_quote_does_not_end_the_message",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-cli/src/main.rs"
      ]
    },
    {
      "code": "FEAT-101",
      "requirement": "R-1",
      "test": "hooks::tests::install_registers_session_summary",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-101",
      "requirement": "R-2",
      "test": "hooks::tests::uninstall_removes_session_summary",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-102",
      "requirement": "R-2",
      "test": "hooks::tests::shipped_scripts_are_not_stubs",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-103",
      "requirement": "R-1",
      "test": "cli_reads_in_an_untracked_folder_create_nothing",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-103",
      "requirement": "R-2",
      "test": "cli_reads_in_an_untracked_folder_create_nothing",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-104",
      "requirement": "R-1",
      "test": "open_hint_names_the_built_in_monitor",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": [
        "api/crates/kanbanr-cli/src/main.rs"
      ]
    },
    {
      "code": "FEAT-105",
      "requirement": "R-1",
      "test": "scm::tests::an_unborn_head_is_the_default_branch",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": [
        "api/crates/kanbanr-core/src/coderepo.rs"
      ]
    },
    {
      "code": "FEAT-105",
      "requirement": "R-2",
      "test": "cli_the_first_commit_of_a_new_repo_is_allowed",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-105",
      "requirement": "R-3",
      "test": "cli_the_first_commit_of_a_new_repo_is_allowed",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-108",
      "requirement": "R-1",
      "test": "tests::a_heredoc_body_is_not_a_commit",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-cli/src/main.rs"
      ]
    },
    {
      "code": "FEAT-108",
      "requirement": "R-2",
      "test": "tests::a_heredoc_body_is_not_a_commit",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-cli/src/main.rs"
      ]
    },
    {
      "code": "FEAT-109",
      "requirement": "R-1",
      "test": "the_review_queue_lists_work_finished_without_agreement",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-110",
      "requirement": "R-1",
      "test": "cli_a_closed_pipe_is_not_a_panic",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-111",
      "requirement": "R-1",
      "test": "tests::the_docs_guard_ignores_paths_outside_the_repo",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": [
        "api/crates/kanbanr-core/src/claude.rs"
      ]
    },
    {
      "code": "FEAT-111",
      "requirement": "R-2",
      "test": "tests::the_docs_guard_suggests_a_usable_board_path",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": [
        "api/crates/kanbanr-core/src/claude.rs"
      ]
    },
    {
      "code": "FEAT-112",
      "requirement": "R-1",
      "test": "readiness_is_one_answer_across_surfaces",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-112",
      "requirement": "R-2",
      "test": "readiness_golden_matches_legacy_reports",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": [
        "api/crates/kanbanr-core/src/readiness.rs"
      ]
    },
    {
      "code": "FEAT-113",
      "requirement": "R-1",
      "test": "gates_block_and_list_what_is_missing",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-113",
      "requirement": "R-2",
      "test": "gates_warn_and_move",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-113",
      "requirement": "R-3",
      "test": "an_override_is_recorded_in_history",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-113",
      "requirement": "R-4",
      "test": "effective_gates_reproduce_the_legacy_gate",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-113",
      "requirement": "R-5",
      "test": "unknown_gate_names_are_rejected",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-114",
      "requirement": "R-1",
      "test": "signoffs_are_recorded_with_identity_and_revision",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-114",
      "requirement": "R-2",
      "test": "a_signoff_lapses_when_the_definition_changes",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-114",
      "requirement": "R-3",
      "test": "a_signoff_needs_an_identity",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-115",
      "requirement": "R-1",
      "test": "start_branches_where_the_gate_says",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-115",
      "requirement": "R-2",
      "test": "finish_reaches_a_terminal_through_an_allowed_edge",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-115",
      "requirement": "R-3",
      "test": "auto_advance_respects_the_gate",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-116",
      "requirement": "R-1",
      "test": "presets_apply_with_their_gates",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-116",
      "requirement": "R-2",
      "test": "an_unknown_preset_is_refused",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-116",
      "requirement": "R-3",
      "test": "workflow_files_round_trip",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-117",
      "requirement": "R-1",
      "test": "check_names_what_the_next_stage_needs",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-117",
      "requirement": "R-2",
      "test": "doctor_is_phase_aware",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-119",
      "requirement": "R-1",
      "test": "closing_a_sprint_carries_unfinished_work",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-119",
      "requirement": "R-2",
      "test": "burndown_is_derived_from_history",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-119",
      "requirement": "R-3",
      "test": "sprint_planning_warns_over_capacity",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-119",
      "requirement": "R-4",
      "test": "burn_rate_reports_only_where_sprints_are_on",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-120",
      "requirement": "R-1",
      "test": "a_cut_ships_only_what_is_done",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-120",
      "requirement": "R-2",
      "test": "a_cut_writes_release_notes",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-120",
      "requirement": "R-3",
      "test": "a_cut_carries_unfinished_items",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-120",
      "requirement": "R-4",
      "test": "releases_only_where_switched_on",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-121",
      "requirement": "R-1",
      "test": "the_estimate_unit_drives_capacity_and_checks",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-121",
      "requirement": "R-2",
      "test": "cadence_capabilities_are_off_unless_switched_on",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-122",
      "requirement": "R-2",
      "test": "scrum_refuses_work_outside_the_sprint",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-122",
      "requirement": "R-3",
      "test": "presets_set_the_cadence_switches",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-125",
      "requirement": "R-1",
      "test": "readiness::tests::exempt_and_undefined_items",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-125",
      "requirement": "R-1",
      "test": "tests::scrum_refuses_work_outside_the_sprint",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-127",
      "requirement": "R-1",
      "test": "tests::the_guard_judges_the_repository_the_command_commits_in",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-cli/src/main.rs"
      ]
    },
    {
      "code": "FEAT-128",
      "requirement": "R-1",
      "test": "git::tests::the_first_commit_carries_the_users_identity",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-128",
      "requirement": "R-2",
      "test": "git::tests::a_new_repository_gets_no_placeholder_identity",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-128",
      "requirement": "R-3",
      "test": "git::tests::no_identity_refuses_to_commit",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-128",
      "requirement": "R-4",
      "test": "tests::init_sets_the_identity_before_the_first_commit",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-cli/src/main.rs"
      ]
    },
    {
      "code": "FEAT-128",
      "requirement": "R-5",
      "test": "doctor::tests::a_placeholder_identity_is_reported",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-129",
      "requirement": "R-1",
      "test": "the_monitor_is_served_from_the_binary_with_no_ui_dir",
      "state": "red",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-129",
      "requirement": "R-2",
      "test": "tests::the_docs_guard_follows_a_symlinked_folder",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": [
        "api/crates/kanbanr-core/src/claude.rs"
      ]
    },
    {
      "code": "FEAT-135",
      "requirement": "R-2",
      "test": "git::tests::a_board_ignores_its_session_summaries",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-137",
      "requirement": "R-1",
      "test": "sprints::tests::a_stage_marked_done_burns_down_the_day_it_is_reached",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-137",
      "requirement": "R-2",
      "test": "sprints::tests::without_a_marked_stage_the_end_statuses_count",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-137",
      "requirement": "R-3",
      "test": "config::tests::the_scrum_preset_counts_done_for_the_burndown",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-138",
      "requirement": "R-1",
      "test": "releases::tests::a_release_counts_done_items_as_finished",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-140",
      "requirement": "R-1",
      "test": "check:markdown — a document with <script>, onerror= and a javascript: link renders without them, and headings, tables, code, links and images still render",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-141",
      "requirement": "R-1",
      "test": "skill::tests::install_writes_the_embedded_skill_and_status_matches",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-141",
      "requirement": "R-2",
      "test": "skill::tests::a_linked_skill_is_left_alone",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-141",
      "requirement": "R-4",
      "test": "self_update::tests::the_skill_follows_the_program",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-142",
      "requirement": "R-2",
      "test": "backend::tests::a_failed_push_is_reported_and_stays_pending",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-142",
      "requirement": "R-3",
      "test": "backend::tests::a_debounced_board_pushes_across_separate_commands",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-142",
      "requirement": "R-4",
      "test": "backend::tests::the_board_setting_applies_and_the_environment_overrides_it",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-142",
      "requirement": "R-5",
      "test": "doctor::tests::a_board_far_ahead_of_its_remote_is_reported",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-151",
      "requirement": "R-1",
      "test": "unknown fields survive move, task state and edit",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-153",
      "requirement": "R-1",
      "test": "adr accept and reject record status, decider, date and reason",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-153",
      "requirement": "R-2",
      "test": "accepting a decision with an empty section is refused",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-156",
      "requirement": "R-1",
      "test": "the last task does not complete an item with an unproven requirement",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-156",
      "requirement": "R-2",
      "test": "a batch that adds open tasks after completing the last one does not advance the item",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-158",
      "requirement": "R-3",
      "test": "self-update installs the new .vsix into an editor that lists kanbanr.kanbanr, and not into one that does not",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-159",
      "requirement": "R-6",
      "test": "approve, ratify and signoff with a stale --rev are refused and change nothing",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-162",
      "requirement": "R-1",
      "test": "timestamps_with_different_fraction_lengths_order_by_instant",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-167",
      "requirement": "R-1",
      "test": "concurrent_installs_do_not_share_a_download_folder",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": [
        "api/crates/kanbanr-cli/src/editor.rs"
      ]
    },
    {
      "code": "FEAT-168",
      "requirement": "R-1",
      "test": "process_check_reports_problems_and_changes_nothing",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-168",
      "requirement": "R-2",
      "test": "one_validator_refuses_what_the_store_refused",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-168",
      "requirement": "R-3",
      "test": "every_check_is_listed_with_a_description",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": [
        "api/crates/kanbanr-core/src/readiness.rs"
      ]
    },
    {
      "code": "FEAT-168",
      "requirement": "R-3",
      "test": "the_guides_check_table_matches_process_checks",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": [
        "api/crates/kanbanr-core/src/readiness.rs"
      ]
    },
    {
      "code": "FEAT-169",
      "requirement": "R-1",
      "test": "save_keeps_the_process_where_chosen_and_versions_changes",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-169",
      "requirement": "R-2",
      "test": "a_name_resolves_board_then_personal_then_builtin",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-169",
      "requirement": "R-3",
      "test": "a_teammate_clone_applies_the_boards_process",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-169",
      "requirement": "R-4",
      "test": "applying_a_named_process_records_where_it_came_from",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-169",
      "requirement": "R-5",
      "test": "the_personal_folder_is_never_a_marker",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-170",
      "requirement": "R-1",
      "test": "doctor_reports_a_newer_or_edited_process",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-170",
      "requirement": "R-2",
      "test": "process_diff_names_what_changed",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-170",
      "requirement": "R-3",
      "test": "update_applies_on_request_and_keeps_occupied_statuses",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-171",
      "requirement": "R-5",
      "test": "process_check_reads_a_draft_from_stdin",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-176",
      "requirement": "R-1",
      "test": "cargo test --workspace",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-176",
      "requirement": "R-2",
      "test": "architecture::front_ends_are_thin",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-177",
      "requirement": "R-1",
      "test": "server::contract_matches_openapi",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-server/tests/contract.rs"
      ]
    },
    {
      "code": "FEAT-178",
      "requirement": "R-1",
      "test": "release::ui_bundle_attached",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-178",
      "requirement": "R-2",
      "test": "web::api_base_url_configurable",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-178",
      "requirement": "R-3",
      "test": "web::standalone_is_read_only",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-179",
      "requirement": "R-2",
      "test": "readiness::tests::spec_sections_gate",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-179",
      "requirement": "R-3",
      "test": "readiness::tests::spec_sections_in_vocabulary",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-180",
      "requirement": "R-2",
      "test": "readiness::tests::affects_docs_round_trips",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-180",
      "requirement": "R-3",
      "test": "readiness::tests::docs_updated_gate",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-180",
      "requirement": "R-4",
      "test": "readiness::tests::affects_docs_unknown_is_error",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-181",
      "requirement": "R-1",
      "test": "markdownHtml autolinks board references",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-181",
      "requirement": "R-2",
      "test": "doctor::tests::broken_board_references_reported",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-181",
      "requirement": "R-3",
      "test": "trace::tests::doc_links_are_trace_edges",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-182",
      "requirement": "R-1",
      "test": "signoff_withdraw_stops_counting",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-182",
      "requirement": "R-2",
      "test": "signoff_withdraw_requires_reason",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-182",
      "requirement": "R-3",
      "test": "review_offers_only_next_stage_signoffs",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-182",
      "requirement": "R-4",
      "test": "review_offers_signoff_only_when_requires_met",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-182",
      "requirement": "R-5",
      "test": "unapprove_requires_reason",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-183",
      "requirement": "R-1",
      "test": "release_stage_recorded_with_history",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-183",
      "requirement": "R-2",
      "test": "promote_candidate_creates_branch",
      "state": "red",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-183",
      "requirement": "R-3",
      "test": "promote_production_cuts_tags_merges",
      "state": "red",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-183",
      "requirement": "R-4",
      "test": "promote_production_refuses_unclean_merge",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-183",
      "requirement": "R-5",
      "test": "promote_back_requires_reason_and_not_from_production",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-184",
      "requirement": "R-1",
      "test": "patch_release_branches_from_parent_tag",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-184",
      "requirement": "R-2",
      "test": "patch_release_notes_show_parent_and_additions",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": [
        "api/crates/kanbanr-core/src/releases.rs"
      ]
    },
    {
      "code": "FEAT-184",
      "requirement": "R-3",
      "test": "patch_release_reports_forward_merge",
      "state": "red",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-184",
      "requirement": "R-4",
      "test": "promote_without_branch_makes_it_first",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-184",
      "requirement": "R-5",
      "test": "patch_production_tags_without_moving_main",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-185",
      "requirement": "R-1",
      "test": "review_queue_asks_release_for_ready_item",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-185",
      "requirement": "R-2",
      "test": "monitor_promote_matches_cli",
      "state": "red",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-187",
      "requirement": "R-2",
      "test": "yaml::tests::board_files_round_trip",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-187",
      "requirement": "R-3",
      "test": "models::tests::content_rev_is_writer_independent",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-187",
      "requirement": "R-4",
      "test": "migration_keeps_current_approvals_current",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/migrate.rs"
      ]
    },
    {
      "code": "FEAT-187",
      "requirement": "R-5",
      "test": "migration_without_history_lapses_and_reports",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/migrate.rs"
      ]
    },
    {
      "code": "FEAT-187",
      "requirement": "R-6",
      "test": "a_migrated_board_is_too_new_for_older_readers",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/migrate.rs"
      ]
    },
    {
      "code": "FEAT-188",
      "requirement": "R-1",
      "test": "roles_assigned_once",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": [
        "api/crates/kanbanr-core/src/config.rs"
      ]
    },
    {
      "code": "FEAT-188",
      "requirement": "R-2",
      "test": "presets_declare_roles",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": [
        "api/crates/kanbanr-core/src/config.rs"
      ]
    },
    {
      "code": "FEAT-188",
      "requirement": "R-3",
      "test": "role_addressed_gates_apply",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-188",
      "requirement": "R-4",
      "test": "duplicate_role_refused",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": [
        "api/crates/kanbanr-core/src/config.rs"
      ]
    },
    {
      "code": "FEAT-189",
      "requirement": "R-1",
      "test": "git_model_follows_cadence",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": [
        "api/crates/kanbanr-core/src/gitmodel.rs"
      ]
    },
    {
      "code": "FEAT-189",
      "requirement": "R-2",
      "test": "start_branches_from_integration_line",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-189",
      "requirement": "R-3",
      "test": "sprint_start_creates_branch",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-189",
      "requirement": "R-4",
      "test": "hook_guards_integration_lines",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-189",
      "requirement": "R-5",
      "test": "git_model_never_pushes",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": [
        "api/crates/kanbanr-core/src/gitmodel.rs"
      ]
    },
    {
      "code": "FEAT-190",
      "requirement": "R-1",
      "test": "integrate_merges_item_branch",
      "state": "red",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-190",
      "requirement": "R-2",
      "test": "integrate_merge_conflict_refused",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-190",
      "requirement": "R-3",
      "test": "carry_over_catch_up_merge",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-190",
      "requirement": "R-4",
      "test": "fixes_forward_merged",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-191",
      "requirement": "R-1",
      "test": "git_doctor_unmerged_integrated_items",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-191",
      "requirement": "R-2",
      "test": "git_doctor_unfinished_commits_on_line",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-191",
      "requirement": "R-3",
      "test": "git_doctor_orphans_and_forward_merges",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-192",
      "requirement": "R-1",
      "test": "marker_resolves_from_linked_worktree",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-193",
      "requirement": "R-1",
      "test": "presets_include_method_gates",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": [
        "api/crates/kanbanr-core/src/config.rs"
      ]
    },
    {
      "code": "FEAT-193",
      "requirement": "R-2",
      "test": "method_gates_opt_out",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-194",
      "requirement": "R-2",
      "test": "setup_asks_cadence_and_shows_git_model",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-195",
      "requirement": "R-1",
      "test": "board_outside_the_fence_is_refused",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-195",
      "requirement": "R-2",
      "test": "tests_run_inside_the_fence",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-196",
      "requirement": "R-1",
      "test": "project_delete_leaves_no_folder",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-196",
      "requirement": "R-1",
      "test": "daylog::tests::append_never_recreates_a_project",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-197",
      "requirement": "R-1",
      "test": "coverage::tests::rules_parse_and_validate",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-197",
      "requirement": "R-1",
      "test": "tests::set_coverage_refuses_invalid_rules",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-197",
      "requirement": "R-2",
      "test": "coverage::tests::references_count_links_tokens_and_relative_links",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-197",
      "requirement": "R-3",
      "test": "coverage::tests::stage_order_skips_no_ops_and_resolves_roles",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-197",
      "requirement": "R-4",
      "test": "coverage::tests::no_rules_no_effect",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-197",
      "requirement": "R-4",
      "test": "local_mode::coverage_silent_without_rules",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-197",
      "requirement": "R-5",
      "test": "local_mode::coverage_warns_on_item_events",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-197",
      "requirement": "R-6",
      "test": "local_mode::coverage_warns_on_adr_accept_and_doc_write",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-197",
      "requirement": "R-7",
      "test": "tests::coverage_reports_all_at_sprint_close_and_cut",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-197",
      "requirement": "R-8",
      "test": "readiness::tests::docs_cover_gate",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-197",
      "requirement": "R-8",
      "test": "tests::docs_cover_blocks_move_until_covered",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-197",
      "requirement": "R-9",
      "test": "eventing::tests::coverage_gap_event",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-197",
      "requirement": "R-10",
      "test": "doctor::tests::doctor_lists_uncovered_rules",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-197",
      "requirement": "R-11",
      "test": "tests::default_affects_docs_on_entry",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-197",
      "requirement": "R-11",
      "test": "config::tests::default_affects_docs_by_role",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-197",
      "requirement": "R-12",
      "test": "readiness::tests::every_check_is_listed_with_a_description",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-197",
      "requirement": "R-12",
      "test": "readiness::tests::the_guides_check_table_matches_process_checks",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-197",
      "requirement": "R-12",
      "test": "readiness::tests::docs_cover_reads_and_narrows",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-197",
      "requirement": "R-13",
      "test": "coverage::tests::annotate_never_fails_a_write",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-197",
      "requirement": "R-14",
      "test": "readiness::tests::docs_cover_unknown_rule_is_error",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-197",
      "requirement": "R-15",
      "test": "coverage::tests::snapshot_reads_only_source_docs_linearly",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-197",
      "requirement": "R-17",
      "test": "tests::rename_status_updates_coverage_rules",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-198",
      "requirement": "R-1",
      "test": "scripts/tests/test_ci_local.py::test_verdict_only",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-199",
      "requirement": "R-1",
      "test": "mermaid::tests::gate_notes_name_real_states",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-200",
      "requirement": "R-1",
      "test": "mermaid_lint::tests::extracts_mermaid_blocks_with_file_lines",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/mermaid-lint/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-200",
      "requirement": "R-1",
      "test": "mermaid_lint::tests::ignores_mermaid_inside_other_fences",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/mermaid-lint/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-200",
      "requirement": "R-1",
      "test": "dispatch::tests::write_reports_diagram_warnings",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-200",
      "requirement": "R-2",
      "test": "dispatch::tests::write_reports_diagram_warnings",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-200",
      "requirement": "R-2",
      "test": "local_mode::cli_feature_add_prints_diagram_warning",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-200",
      "requirement": "R-3",
      "test": "store::tests::strict_diagrams_refuse_the_write",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-200",
      "requirement": "R-3",
      "test": "store::tests::strict_diagrams_refuse_the_whole_batch",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-200",
      "requirement": "R-4",
      "test": "mermaid_lint::tests::empty_and_unknown_type",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/mermaid-lint/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-200",
      "requirement": "R-4",
      "test": "mermaid_lint::tests::lint_cases_fixture",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/mermaid-lint/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-200",
      "requirement": "R-5",
      "test": "mermaid_lint::tests::semicolon_in_text",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/mermaid-lint/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-200",
      "requirement": "R-5",
      "test": "mermaid_lint::tests::lint_cases_fixture",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/mermaid-lint/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-200",
      "requirement": "R-6",
      "test": "mermaid_lint::tests::flowchart_label_punctuation",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/mermaid-lint/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-200",
      "requirement": "R-6",
      "test": "mermaid_lint::tests::lint_cases_fixture",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/mermaid-lint/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-200",
      "requirement": "R-7",
      "test": "mermaid_lint::tests::end_is_never_an_id",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/mermaid-lint/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-200",
      "requirement": "R-7",
      "test": "mermaid_lint::tests::lint_cases_fixture",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/mermaid-lint/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-200",
      "requirement": "R-8",
      "test": "mermaid_lint::tests::blocks_are_balanced",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/mermaid-lint/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-200",
      "requirement": "R-8",
      "test": "mermaid_lint::tests::lint_cases_fixture",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/mermaid-lint/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-200",
      "requirement": "R-9",
      "test": "mermaid_lint::tests::sequence_lines_are_statements",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/mermaid-lint/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-200",
      "requirement": "R-9",
      "test": "mermaid_lint::tests::lint_cases_fixture",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/mermaid-lint/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-200",
      "requirement": "R-10",
      "test": "check:diagram-lint",
      "state": "red",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-200",
      "requirement": "R-10",
      "test": "scripts/check-diagram-lint.mjs",
      "state": "green",
      "found": false,
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "FEAT-200",
      "requirement": "R-10",
      "test": "mermaid_lint::tests::lint_cases_fixture",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/mermaid-lint/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-200",
      "requirement": "R-11",
      "test": "doctor::tests::doctor_lists_diagram_findings",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-200",
      "requirement": "R-12",
      "test": "readiness::tests::diagrams_valid_in_vocabulary",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-200",
      "requirement": "R-12",
      "test": "readiness::tests::the_guides_check_table_matches_process_checks",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-200",
      "requirement": "R-12",
      "test": "local_mode::cli_process_check_accepts_diagrams_valid",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-200",
      "requirement": "R-13",
      "test": "readiness::tests::diagrams_valid_gate_blocks_and_names_findings",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-200",
      "requirement": "R-14",
      "test": "check:diagram-review",
      "state": "red",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-200",
      "requirement": "R-14",
      "test": "scripts/check-diagram-review.mjs",
      "state": "green",
      "found": false,
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "FEAT-200",
      "requirement": "R-14",
      "test": "checkBlocks",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-200",
      "requirement": "R-14",
      "test": "locateError",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-200",
      "requirement": "R-14",
      "test": "approveBlocker",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-200",
      "requirement": "R-14",
      "test": "check:api-types",
      "state": "red",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-200",
      "requirement": "R-14",
      "test": "contract_matches_openapi",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-200",
      "requirement": "R-15",
      "test": "check:diagram-review",
      "state": "red",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-200",
      "requirement": "R-15",
      "test": "locateError",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-200",
      "requirement": "R-15",
      "test": "check:markdown",
      "state": "red",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-200",
      "requirement": "R-16",
      "test": "mermaid_lint::tests::lint_is_linear",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/mermaid-lint/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-200",
      "requirement": "R-17",
      "test": "config::tests::diagrams_config_defaults_off_and_round_trips",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-200",
      "requirement": "R-17",
      "test": "local_mode::cli_config_diagrams_strict_toggles",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-200",
      "requirement": "R-18",
      "test": "skill::tests::skill_carries_diagram_guidance",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-200",
      "requirement": "R-18",
      "test": "diagrams_valid",
      "state": "green",
      "found": false,
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "FEAT-201",
      "requirement": "R-1",
      "test": "boardreadme::tests::readme_walks_a_reader_to_the_board",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-201",
      "requirement": "R-2",
      "test": "boardreadme::tests::owner_text_is_kept",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-201",
      "requirement": "R-3",
      "test": "new_board_has_a_readme",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-202",
      "requirement": "R-1",
      "test": "build_scripts_read_the_manifest_dir_at_run_time",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-203",
      "requirement": "R-1",
      "test": "check:docs",
      "state": "red",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-203",
      "requirement": "R-2",
      "test": "monitor_diagrams_render_with_pele",
      "state": "green",
      "found": false,
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "FEAT-204",
      "requirement": "R-1",
      "test": "signoff_completes_a_held_item",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-205",
      "requirement": "R-1",
      "test": "readiness::tests::next_stage_names_signoffs_and_open_tasks",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-205",
      "requirement": "R-2",
      "test": "web::card_says_what_is_next",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-206",
      "requirement": "R-1",
      "test": "ci.yml supply-chain: cargo deny and cargo audit",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-206",
      "requirement": "R-2",
      "test": "cargo test --workspace",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-207",
      "requirement": "R-2",
      "test": "cargo test --workspace",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-208",
      "requirement": "R-1",
      "test": "promote_through_the_daemon_uses_the_repository_it_was_started_in",
      "state": "red",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-208",
      "requirement": "R-1",
      "test": "monitor_promote_matches_cli",
      "state": "red",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-211",
      "requirement": "R-2",
      "test": "cargo test --workspace",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-212",
      "requirement": "R-1",
      "test": "release_gates_read_beside_stage_names",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/releasegates.rs"
      ]
    },
    {
      "code": "FEAT-212",
      "requirement": "R-1",
      "test": "release_stage_routes_round_trip",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/dispatch.rs"
      ]
    },
    {
      "code": "FEAT-212",
      "requirement": "R-2",
      "test": "release_gates_validated",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/releasegates.rs"
      ]
    },
    {
      "code": "FEAT-212",
      "requirement": "R-3",
      "test": "default_release_gates_reproduce_today",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/releasegates.rs"
      ]
    },
    {
      "code": "FEAT-212",
      "requirement": "R-3",
      "test": "promote_production_cuts_tags_merges",
      "state": "red",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-212",
      "requirement": "R-4",
      "test": "promotion_refused_lists_every_missing_condition",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/releases.rs"
      ]
    },
    {
      "code": "FEAT-212",
      "requirement": "R-4",
      "test": "condition_met_by_same_promotion_counts",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/releases.rs"
      ]
    },
    {
      "code": "FEAT-212",
      "requirement": "R-5",
      "test": "move_main_stage_fast_forwards_without_tagging",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/releases.rs"
      ]
    },
    {
      "code": "FEAT-212",
      "requirement": "R-6",
      "test": "cut_tags_main_only_when_pushed",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/releases.rs"
      ]
    },
    {
      "code": "FEAT-212",
      "requirement": "R-7",
      "test": "pushed_condition_reads_remote_tracking_ref",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/coderepo.rs"
      ]
    },
    {
      "code": "FEAT-212",
      "requirement": "R-7",
      "test": "promote_fetches_and_works_offline",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/releases.rs"
      ]
    },
    {
      "code": "FEAT-212",
      "requirement": "R-8",
      "test": "version_template_sets_first_or_every_match",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/releaseprep.rs"
      ]
    },
    {
      "code": "FEAT-212",
      "requirement": "R-8",
      "test": "changelog_heading_dated_with_compare_links",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/releaseprep.rs"
      ]
    },
    {
      "code": "FEAT-212",
      "requirement": "R-8",
      "test": "commit_files_moves_branch_without_checkout",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/coderepo.rs"
      ]
    },
    {
      "code": "FEAT-212",
      "requirement": "R-8",
      "test": "prepare_commits_version_changelog_and_notes",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/releases.rs"
      ]
    },
    {
      "code": "FEAT-212",
      "requirement": "R-8",
      "test": "version_files_allow_several_entries_per_path",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-cli/src/main.rs"
      ]
    },
    {
      "code": "FEAT-212",
      "requirement": "R-8",
      "test": "prepare_applies_every_entry_for_a_file",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/releases.rs"
      ]
    },
    {
      "code": "FEAT-212",
      "requirement": "R-9",
      "test": "prepare_refuses_unmatched_version_file",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/releases.rs"
      ]
    },
    {
      "code": "FEAT-212",
      "requirement": "R-10",
      "test": "prepare_with_nothing_configured_makes_no_commit",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/releases.rs"
      ]
    },
    {
      "code": "FEAT-212",
      "requirement": "R-11",
      "test": "failed_promotion_undoes_every_step",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/releases.rs"
      ]
    },
    {
      "code": "FEAT-212",
      "requirement": "R-12",
      "test": "web::release_button_says_what_it_does",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-212",
      "requirement": "R-12",
      "test": "release_plan_route_matches_promote",
      "state": "red",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-212",
      "requirement": "R-13",
      "test": "promote_plan_changes_nothing",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-212",
      "requirement": "R-14",
      "test": "promote_refuses_when_release_moved_since_plan",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/releases.rs"
      ]
    },
    {
      "code": "FEAT-212",
      "requirement": "R-15",
      "test": "release_gates_survive_cadence_put",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/dispatch.rs"
      ]
    },
    {
      "code": "FEAT-212",
      "requirement": "R-16",
      "test": "release_flow_as_lived_with_0_2_1",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-212",
      "requirement": "R-17",
      "test": "an_empty_release_cannot_be_promoted",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-212",
      "requirement": "R-17",
      "test": "web::release_button_says_what_it_does",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-213",
      "requirement": "R-1",
      "test": "guards_route_reports_every_guard_rail",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/dispatch.rs"
      ]
    },
    {
      "code": "FEAT-213",
      "requirement": "R-2",
      "test": "daemon_serves_git_model_with_its_repository",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-213",
      "requirement": "R-3",
      "test": "web::workflow_shows_cadence_git_model_and_guards",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-214",
      "requirement": "R-1",
      "test": "agentscope::tests::brief_names_item_branch_and_claim",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-214",
      "requirement": "R-1",
      "test": "scope_issue_records_and_prints_the_brief",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-214",
      "requirement": "R-2",
      "test": "scope_claim_binds_a_worktree",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-214",
      "requirement": "R-3",
      "test": "agentscope::tests::build_scope_allows_only_own_item_task_and_test_states",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-214",
      "requirement": "R-3",
      "test": "agentscope::tests::design_scope_refuses_every_write",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-214",
      "requirement": "R-3",
      "test": "agentscope::tests::requested_maps_routes_and_batch_ops",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-214",
      "requirement": "R-3",
      "test": "scoped_agent_records_task_and_test_but_cannot_move",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-214",
      "requirement": "R-4",
      "test": "agentscope::tests::resolve_fails_closed",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-214",
      "requirement": "R-4",
      "test": "agent_worktree_without_scope_is_refused",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-214",
      "requirement": "R-4",
      "test": "agentscope::tests::a_board_holding_scopes_is_governed_wherever_it_is",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-214",
      "requirement": "R-5",
      "test": "agentscope::tests::commit_verdict_scoped",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-214",
      "requirement": "R-5",
      "test": "scoped_commits_only_on_item_branch",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-214",
      "requirement": "R-6",
      "test": "scoped_agent_cannot_push_or_sync",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-214",
      "requirement": "R-7",
      "test": "scoped_writes_are_attributed",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-214",
      "requirement": "R-8",
      "test": "agentscope::tests::scope_state_derives_issued_active_expired_revoked",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-214",
      "requirement": "R-8",
      "test": "revoked_and_expired_scopes_refuse",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-214",
      "requirement": "R-9",
      "test": "agentscope::tests::drift_counts_commits_after_last_task_change",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-214",
      "requirement": "R-9",
      "test": "scope_drift_is_reported",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-214",
      "requirement": "R-10",
      "test": "web::check-agent-scopes",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-214",
      "requirement": "R-10",
      "test": "dispatch::tests::scopes_route_lists_state",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-214",
      "requirement": "R-11",
      "test": "main_session_unchanged_with_scopes_on_board",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-214",
      "requirement": "R-12",
      "test": "skill::tests::skill_issues_a_scope_before_each_sub_agent",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-214",
      "requirement": "R-13",
      "test": "outside_core_commands_refused_in_agent_worktree",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-214",
      "requirement": "R-13",
      "test": "architecture::tests::front_ends_are_thin",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-214",
      "requirement": "R-14",
      "test": "scoped_task_completion_holds_auto_advance",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-214",
      "requirement": "R-14",
      "test": "store::tests::hold_skips_auto_advance",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-215",
      "requirement": "R-1",
      "test": "skill_states_sub_agent_boundaries",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-cli/src/skill.rs"
      ]
    },
    {
      "code": "FEAT-216",
      "requirement": "R-1",
      "test": "release_notes_read_from_the_release_branch",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/releases.rs"
      ]
    },
    {
      "code": "FEAT-216",
      "requirement": "R-2",
      "test": "set_release_notes_commits_onto_the_release_branch",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/releases.rs"
      ]
    },
    {
      "code": "FEAT-216",
      "requirement": "R-2",
      "test": "saving_notes_moves_main_that_holds_the_release",
      "state": "green",
      "found": true,
      "defined_at_rev": null,
      "elsewhere": [
        "api/crates/kanbanr-core/src/releases.rs"
      ]
    },
    {
      "code": "FEAT-216",
      "requirement": "R-3",
      "test": "cli_release_notes_shows_and_saves",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-216",
      "requirement": "R-4",
      "test": "web::release_notes_section",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-217",
      "requirement": "R-1",
      "test": "tests::codes_follow_the_kind_with_a_counter_per_prefix",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-217",
      "requirement": "R-2",
      "test": "tests::an_unconfigured_project_keeps_feat_codes",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-217",
      "requirement": "R-2",
      "test": "tests::code_generation_is_sequential",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-217",
      "requirement": "R-3",
      "test": "config::tests::prefix_for_falls_back_to_feature_then_default",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-217",
      "requirement": "R-4",
      "test": "tests::a_kind_change_never_renames",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-217",
      "requirement": "R-5",
      "test": "config::tests::codes_problems_name_the_entry",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-217",
      "requirement": "R-5",
      "test": "tests::set_codes_refuses_and_changes_nothing",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-217",
      "requirement": "R-6",
      "test": "tests::batch_numbers_each_kind_in_bundle_order",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-217",
      "requirement": "R-7",
      "test": "refs::tests::finder_matches_the_shared_fixture",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-217",
      "requirement": "R-7",
      "test": "check:markdown",
      "state": "red",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-217",
      "requirement": "R-8",
      "test": "flow::tests::a_kind_coded_defect_starts_on_its_fix_branch",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-217",
      "requirement": "R-8",
      "test": "scm::tests::kind_prefixed_codes_round_trip_branch_and_trailer",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-217",
      "requirement": "R-8",
      "test": "kind_coded_item_start_commit_why",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-217",
      "requirement": "R-9",
      "test": "tests::an_unconfigured_reader_handles_kind_coded_items",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-217",
      "requirement": "R-10",
      "test": "tests::other_config_writes_keep_codes",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FEAT-217",
      "requirement": "R-11",
      "test": "doctor::tests::doctor_reports_invalid_codes",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-217",
      "requirement": "R-12",
      "test": "config_codes_sets_shows_and_clears",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-218",
      "requirement": "R-1",
      "test": "scripts/tests/test_ci_local.py::test_scoped_agent_writes_pass",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-218",
      "requirement": "R-2",
      "test": "scripts/tests/test_ci_local.py::test_agent_writes_outside_their_scope_fail",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-219",
      "requirement": "R-1",
      "test": "releases::tests::promote_fetches_and_works_offline",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-001",
      "requirement": "R-1",
      "test": "export::tests::item_says_its_release",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-001",
      "requirement": "R-1",
      "test": "web::item_release_chip",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-001",
      "requirement": "R-2",
      "test": "export::tests::no_release_line_without_releases",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-002",
      "requirement": "R-1",
      "test": "gates::tests::a_result_is_kept_beside_earlier_ones",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-002",
      "requirement": "R-1",
      "test": "local_mode::gate_record_writes_a_result_and_gate_list_shows_it",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-002",
      "requirement": "R-2",
      "test": "gates::tests::newest_result_for_the_commit_decides",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-002",
      "requirement": "R-2",
      "test": "releases::tests::gate_passed_holds_on_a_recorded_pass",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-002",
      "requirement": "R-2",
      "test": "releases::tests::gate_passed_refuses_without_a_pass",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-002",
      "requirement": "R-2",
      "test": "releases::tests::a_pass_for_another_commit_does_not_count",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-002",
      "requirement": "R-3",
      "test": "releases::tests::gate_passed_does_not_cover_the_preparation_commit",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-002",
      "requirement": "R-4",
      "test": "test_ci_local.RecordsItsVerdict",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-002",
      "requirement": "R-4",
      "test": "test_ci_local.NoPassForADirtyTree",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FTR-002",
      "requirement": "R-5",
      "test": "local_mode::gate_record_refuses_a_pass_on_a_dirty_tree",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-002",
      "requirement": "R-6",
      "test": "releases::tests::no_gate_required_changes_nothing",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-002",
      "requirement": "R-7",
      "test": "local_mode::gates_route_records_what_the_page_posts",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-002",
      "requirement": "R-8",
      "test": "local_mode::the_guard_refuses_gate_record_from_claude",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-002",
      "requirement": "R-8",
      "test": "releases::tests::gate_passed_reads_only_recorded_results",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-002",
      "requirement": "R-9",
      "test": "tests::gate_text_names_no_ci_product",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-cli/src/main.rs"
      ]
    },
    {
      "code": "FTR-003",
      "requirement": "R-1",
      "test": "position::tests::text_roundtrip",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-003",
      "requirement": "R-1",
      "test": "position::tests::bad_text_is_error",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-003",
      "requirement": "R-1",
      "test": "local_mode::cli_view_refuses_a_bad_at_text_with_exit_2",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-003",
      "requirement": "R-2",
      "test": "position::tests::hash_matches_spec_vector",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-003",
      "requirement": "R-2",
      "test": "position::tests::edit_changes_hash",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-003",
      "requirement": "R-2",
      "test": "position::tests::staging_alone_changes_nothing",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-003",
      "requirement": "R-2",
      "test": "position::tests::untracked_counts_ignored_does_not",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-003",
      "requirement": "R-2",
      "test": "position::tests::deleted_uses_dash",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-003",
      "requirement": "R-2",
      "test": "position::tests::revert_to_head_is_clean",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-003",
      "requirement": "R-2",
      "test": "position::tests::mode_change_does_not_count",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-003",
      "requirement": "R-2",
      "test": "position::tests::unborn_head_has_no_commit",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-003",
      "requirement": "R-3",
      "test": "position::tests::shared_file_cases_match",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-003",
      "requirement": "R-3",
      "test": "position::tests::shared_file_covers_required_cases",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-003",
      "requirement": "R-4",
      "test": "position::tests::view_id_matches_the_shared_vector",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-003",
      "requirement": "R-4",
      "test": "views::tests::id_changes_with_position_question_and_facts",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-003",
      "requirement": "R-4",
      "test": "views::tests::facts_cover_board_commit_and_facts_record_not_the_binary",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-003",
      "requirement": "R-5",
      "test": "views::tests::docs_view_repeats_byte_for_byte",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-003",
      "requirement": "R-5",
      "test": "views::tests::docs_view_body_holds_no_clock_host_or_absolute_path",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-003",
      "requirement": "R-6",
      "test": "views::tests::at_a_clean_commit_answers_from_objects",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-003",
      "requirement": "R-6",
      "test": "views::tests::at_the_live_dirty_position_answers",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-003",
      "requirement": "R-6",
      "test": "views::tests::at_an_unavailable_position_lists_the_live_one",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-003",
      "requirement": "R-6",
      "test": "local_mode::cli_view_at_an_unknown_position_exits_6",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-003",
      "requirement": "R-7",
      "test": "views::tests::a_file_changed_during_the_read_gives_no_id",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-003",
      "requirement": "R-7",
      "test": "views::tests::id_only_when_exact",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-003",
      "requirement": "R-8",
      "test": "local_mode::cli_position_prints_the_checkout_position_without_a_board",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-003",
      "requirement": "R-8",
      "test": "local_mode::cli_view_docs_prints_mermaid_and_the_id",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-003",
      "requirement": "R-8",
      "test": "view_daemon::the_daemon_serves_the_position_and_the_docs_view",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-003",
      "requirement": "R-8",
      "test": "local_mode::cli_position_and_view_docs_repeat_at_main_a_branch_and_uncommitted",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-003",
      "requirement": "R-9",
      "test": "views::tests::warnings_travel_with_the_answer",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-003",
      "requirement": "R-9",
      "test": "local_mode::cli_view_prints_warnings_on_stderr_and_in_json",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-003",
      "requirement": "R-10",
      "test": "position::tests::read_position_10k_files_within_budget",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-003",
      "requirement": "R-10",
      "test": "position::tests::view_id_under_100_microseconds",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-003",
      "requirement": "R-11",
      "test": "server::contract_matches_openapi",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-server/tests/contract.rs"
      ]
    },
    {
      "code": "FTR-013",
      "requirement": "R-1",
      "test": "docdrift::tests::names_are_read_from_a_diff_by_pattern",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-013",
      "requirement": "R-1",
      "test": "docdrift::tests::documentation_files_contribute_no_names",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-013",
      "requirement": "R-1",
      "test": "docdrift::tests::item_changes_come_from_commits_that_reference_the_item",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-013",
      "requirement": "R-2",
      "test": "docdrift::tests::linked_texts_come_from_affects_front_matter_adr_and_links",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-013",
      "requirement": "R-3",
      "test": "docdrift::tests::a_text_naming_a_changed_name_is_flagged_with_its_lines",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-013",
      "requirement": "R-3",
      "test": "docdrift::tests::a_text_changed_after_the_commit_is_not_flagged",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-013",
      "requirement": "R-3",
      "test": "docdrift::tests::code_span_only_names_are_not_matched_in_prose",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-013",
      "requirement": "R-4",
      "test": "docdrift::tests::the_same_board_and_history_give_the_same_flags",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-013",
      "requirement": "R-5",
      "test": "the_review_entry_lists_the_texts_to_check_when_docs_folded_is_offered",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FTR-013",
      "requirement": "R-5",
      "test": "signing_off_docs_folded_needs_each_flagged_text_confirmed_or_corrected",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FTR-013",
      "requirement": "R-6",
      "test": "models::tests::a_signoff_records_what_was_checked_and_reads_without_it",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-013",
      "requirement": "R-7",
      "test": "a_merge_reports_the_texts_that_name_what_it_changed",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-013",
      "requirement": "R-8",
      "test": "local_mode::drift_lists_flags_for_the_board_as_text_and_json",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-013",
      "requirement": "R-8",
      "test": "the_drift_route_answers_with_the_same_flags_as_the_command",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FTR-013",
      "requirement": "R-9",
      "test": "the_review_entry_says_the_drift_check_was_skipped_without_a_repository",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FTR-013",
      "requirement": "R-10",
      "test": "docdrift::perf::one_item_on_a_long_history",
      "state": "green",
      "found": true,
      "defined_at_rev": false,
      "elsewhere": [
        "api/crates/kanbanr-core/src/docdrift.rs"
      ]
    },
    {
      "code": "FTR-018",
      "requirement": "R-1",
      "test": "models::tests::part_revs_name_every_part_of_a_definition",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-018",
      "requirement": "R-1",
      "test": "models::tests::part_revs_cover_every_field_content_rev_hashes",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-018",
      "requirement": "R-1",
      "test": "a_verdict_records_the_parts_it_covered",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FTR-018",
      "requirement": "R-2",
      "test": "models::tests::adding_parts_extends_an_approval",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-018",
      "requirement": "R-2",
      "test": "an_approval_stands_while_the_definition_only_grows",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FTR-018",
      "requirement": "R-3",
      "test": "models::tests::changing_or_removing_an_approved_part_lapses",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-018",
      "requirement": "R-3",
      "test": "approval_is_pinned_to_content_and_lapses_when_the_definition_changes",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FTR-018",
      "requirement": "R-4",
      "test": "models::tests::an_approval_without_parts_lapses_on_any_change",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-018",
      "requirement": "R-4",
      "test": "yaml::tests::board_files_round_trip",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-018",
      "requirement": "R-5",
      "test": "readiness::tests::an_extended_approval_passes_a_gate_before_build",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-018",
      "requirement": "R-6",
      "test": "readiness::tests::additions_need_a_decision_before_build",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-018",
      "requirement": "R-6",
      "test": "local_mode::togaf_item_reaches_implementation_with_one_approval",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-018",
      "requirement": "R-7",
      "test": "models::tests::a_signoff_on_an_extended_definition_reviews_the_additions",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-018",
      "requirement": "R-7",
      "test": "local_mode::togaf_item_reaches_implementation_with_one_approval",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-018",
      "requirement": "R-8",
      "test": "models::tests::a_signoff_does_not_restore_a_lapsed_approval",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-018",
      "requirement": "R-9",
      "test": "the_review_queue_lists_additions_once_they_need_a_decision",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FTR-018",
      "requirement": "R-10",
      "test": "the_review_queue_lists_additions_once_they_need_a_decision",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FTR-018",
      "requirement": "R-10",
      "test": "the_review_queue_asks_only_where_agreement_still_matters",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FTR-018",
      "requirement": "R-11",
      "test": "the_review_queue_lists_additions_once_they_need_a_decision",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FTR-019",
      "requirement": "R-1",
      "test": "config::tests::a_chore_path_skips_stages",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-019",
      "requirement": "R-1",
      "test": "config::tests::a_chore_cannot_enter_a_stage_off_its_path",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-019",
      "requirement": "R-1",
      "test": "local_mode::a_chore_moves_straight_from_vision_to_implementation",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-019",
      "requirement": "R-2",
      "test": "tests::a_chore_without_a_statement_or_requirement_is_refused_its_first_move",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FTR-019",
      "requirement": "R-2",
      "test": "tests::a_chore_with_a_statement_goals_and_requirements_moves_on",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FTR-019",
      "requirement": "R-3",
      "test": "tests::a_feature_still_walks_every_togaf_stage",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FTR-019",
      "requirement": "R-4",
      "test": "tests::a_chore_path_drops_design_review_and_keeps_approval_and_docs",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FTR-019",
      "requirement": "R-5",
      "test": "readiness::tests::next_gates_for_a_chore_follow_its_path",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-019",
      "requirement": "R-6",
      "test": "config::tests::a_bad_path_is_refused_when_the_workflow_is_saved",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-019",
      "requirement": "R-7",
      "test": "config::tests::built_in_processes_give_chores_a_lighter_path",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-019",
      "requirement": "R-8",
      "test": "config::tests::a_board_without_paths_loads_and_saves_unchanged",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-019",
      "requirement": "R-8",
      "test": "library::tests::diff_names_a_changed_path",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-019",
      "requirement": "R-9",
      "test": "tests::a_chore_still_needs_the_users_approval_to_start_building",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FTR-019",
      "requirement": "R-10",
      "test": "config::tests::the_working_agreement_names_each_kinds_path",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-020",
      "requirement": "R-1",
      "test": "config::tests::turning_releases_on_sets_the_recommended_stages",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-020",
      "requirement": "R-1",
      "test": "local_mode::releases_on_gives_candidate_main_and_tag",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-020",
      "requirement": "R-2",
      "test": "config::tests::has_ci_adds_the_ci_requirement_to_the_recommended_tag_stage",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-020",
      "requirement": "R-2",
      "test": "config::tests::without_has_ci_tag_requires_only_pushed",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-020",
      "requirement": "R-2",
      "test": "local_mode::config_cadence_has_ci_sets_the_flag",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-020",
      "requirement": "R-3",
      "test": "config::tests::a_board_with_no_stages_keeps_the_four_it_always_had",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-020",
      "requirement": "R-3",
      "test": "config::tests::naming_stages_while_turning_releases_on_keeps_them",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-020",
      "requirement": "R-3",
      "test": "config::tests::cadence_write_on_a_board_with_releases_already_on_adds_nothing",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-020",
      "requirement": "R-4",
      "test": "config::tests::renaming_untouched_recommended_stages_drops_their_gates",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-020",
      "requirement": "R-4",
      "test": "config::tests::a_customised_gate_still_blocks_a_rename",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-020",
      "requirement": "R-5",
      "test": "releasegates::tests::a_stage_asking_and_doing_nothing_is_inert",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-020",
      "requirement": "R-5",
      "test": "local_mode::config_release_stage_warns_about_a_stage_that_does_nothing",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-020",
      "requirement": "R-6",
      "test": "releasegates::tests::the_stage_view_marks_an_inert_stage",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-021",
      "requirement": "R-1",
      "test": "releases::tests::items_merged_holds_when_every_planned_item_is_integrated",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-021",
      "requirement": "R-1",
      "test": "releases::tests::items_merged_refuses_an_item_still_in_implementation",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-021",
      "requirement": "R-1",
      "test": "releases::tests::items_merged_ignores_an_item_in_a_no_op_status",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-021",
      "requirement": "R-2",
      "test": "releases::tests::after_holds_once_the_named_stage_was_entered",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-021",
      "requirement": "R-2",
      "test": "releases::tests::a_named_promotion_cannot_jump_over_a_stage_listed_in_after",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-021",
      "requirement": "R-2",
      "test": "releases::tests::moving_back_to_a_stage_is_not_entering_it",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-021",
      "requirement": "R-3",
      "test": "releases::tests::items_merged_and_after_are_judged_without_a_repository",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-021",
      "requirement": "R-3",
      "test": "local_mode::release_promote_plan_names_the_unmerged_items",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-021",
      "requirement": "R-4",
      "test": "releasegates::tests::after_must_name_an_earlier_stage_of_the_project",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-021",
      "requirement": "R-4",
      "test": "releasegates::tests::an_unknown_check_lists_items_merged",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-021",
      "requirement": "R-5",
      "test": "config::tests::the_recommended_candidate_requires_items_merged",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-021",
      "requirement": "R-5",
      "test": "config::tests::existing_gates_gain_no_condition_by_reading",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-021",
      "requirement": "R-6",
      "test": "local_mode::release_stage_accepts_items_merged_and_after",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-021",
      "requirement": "R-6",
      "test": "releasegates::tests::after_survives_a_round_trip_through_an_older_gate",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-022",
      "requirement": "R-1",
      "test": "local_mode::setup_cadence_question_asks_no_details",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-022",
      "requirement": "R-2",
      "test": "local_mode::where_json_offers_name_and_description_from_the_repository",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-022",
      "requirement": "R-3",
      "test": "local_mode::where_names_the_questions_setup_must_ask",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-022",
      "requirement": "R-4",
      "test": "local_mode::setup_asks_the_charter_as_one_confirmation",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-022",
      "requirement": "R-5",
      "test": "local_mode::setup_asks_once_whether_the_project_has_ci",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-022",
      "requirement": "R-7",
      "test": "sprints::tests::a_planned_sprint_can_be_edited",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-022",
      "requirement": "R-7",
      "test": "local_mode::sprint_edit_changes_a_planned_sprint",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-022",
      "requirement": "R-8",
      "test": "sprints::tests::a_started_sprint_refuses_edits",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-022",
      "requirement": "R-8",
      "test": "sprints::tests::an_edit_with_bad_dates_changes_nothing",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-022",
      "requirement": "R-9",
      "test": "sprints::tests::an_empty_planned_sprint_can_be_removed",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-022",
      "requirement": "R-9",
      "test": "sprints::tests::a_sprint_with_items_or_a_start_is_not_removed",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-022",
      "requirement": "R-10",
      "test": "releases::tests::an_empty_unstarted_release_can_be_removed",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-022",
      "requirement": "R-10",
      "test": "releases::tests::a_release_with_items_a_stage_or_a_patch_is_not_removed",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-022",
      "requirement": "R-10",
      "test": "local_mode::release_remove_deletes_an_empty_release",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-022",
      "requirement": "R-12",
      "test": "sprints::tests::an_edit_keeps_unknown_fields_and_other_sprints",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-023",
      "requirement": "R-1",
      "test": "a_design_signoff_pins_the_design_it_was_given_on",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FTR-023",
      "requirement": "R-1",
      "test": "config::tests::signoff_covers_spec_follows_the_gates_that_ask_for_spec_sections",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-023",
      "requirement": "R-2",
      "test": "readiness::tests::a_changed_spec_lapses_its_signoff",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-023",
      "requirement": "R-2",
      "test": "a_design_signoff_pins_the_design_it_was_given_on",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FTR-023",
      "requirement": "R-3",
      "test": "readiness::tests::spec_pin_ignores_trailing_whitespace",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-023",
      "requirement": "R-4",
      "test": "the_review_queue_brings_back_a_changed_design",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FTR-023",
      "requirement": "R-5",
      "test": "the_review_queue_brings_back_a_changed_design",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FTR-023",
      "requirement": "R-5",
      "test": "review::tests::line_diff_marks_added_and_removed_lines",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-023",
      "requirement": "R-6",
      "test": "the_review_queue_brings_back_a_changed_design",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FTR-023",
      "requirement": "R-8",
      "test": "the_review_queue_brings_back_a_changed_design",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FTR-023",
      "requirement": "R-9",
      "test": "dispatch::tests::a_signoff_on_a_design_that_moved_on_is_refused",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-023",
      "requirement": "R-10",
      "test": "the_review_queue_brings_back_a_changed_design",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-core/src/lib.rs"
      ]
    },
    {
      "code": "FTR-023",
      "requirement": "R-11",
      "test": "export::tests::feature_show_marks_a_design_changed_since_signoff",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-023",
      "requirement": "R-12",
      "test": "readiness::tests::a_signoff_without_a_spec_pin_is_judged_as_before",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-023",
      "requirement": "R-12",
      "test": "yaml::tests::board_files_round_trip",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-024",
      "requirement": "R-1",
      "test": "skill::tests::skill_sends_decisions_to_the_monitor",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-024",
      "requirement": "R-2",
      "test": "skill::tests::skill_sends_decisions_to_the_monitor",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-024",
      "requirement": "R-3",
      "test": "tests::monitor_status_reads_writes_from_meta",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-cli/src/main.rs"
      ]
    },
    {
      "code": "FTR-024",
      "requirement": "R-3",
      "test": "local_mode::open_check_reports_a_monitor_that_is_down",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-024",
      "requirement": "R-4",
      "test": "tests::the_guard_refuses_a_verdict_claude_would_record",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-cli/src/main.rs"
      ]
    },
    {
      "code": "FTR-024",
      "requirement": "R-4",
      "test": "local_mode::the_git_guard_refuses_claude_recording_a_verdict",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-024",
      "requirement": "R-5",
      "test": "tests::the_guard_refuses_a_verdict_claude_would_record",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-cli/src/main.rs"
      ]
    },
    {
      "code": "FTR-024",
      "requirement": "R-6",
      "test": "skill::tests::skill_keeps_plan_mode_for_setup_and_process",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-024",
      "requirement": "R-7",
      "test": "skill::tests::skill_reports_changes_not_events",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-024",
      "requirement": "R-8",
      "test": "skill::tests::skill_adds_rework_before_starting_it",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-024",
      "requirement": "R-9",
      "test": "agentscope::tests::a_build_scope_needs_an_open_task",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-025",
      "requirement": "R-1",
      "test": "config::tests::togaf_counts_migration_as_done",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-025",
      "requirement": "R-1",
      "test": "sprints::tests::a_togaf_item_at_migration_is_not_carried_over",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-025",
      "requirement": "R-2",
      "test": "library::tests::drift_ignores_a_cadence_the_process_leaves_to_the_project",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-025",
      "requirement": "R-3",
      "test": "library::tests::drift_still_reports_a_gate_edit_when_cadence_is_on",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-025",
      "requirement": "R-4",
      "test": "library::tests::drift_of_a_process_with_its_own_cadence_is_unchanged",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-025",
      "requirement": "R-5",
      "test": "library::tests::an_older_togaf_project_sees_the_new_preset_as_newer_only",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-026",
      "requirement": "R-1",
      "test": "releases::tests::the_tag_stage_tags_but_does_not_ship_when_stages_follow",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-026",
      "requirement": "R-1",
      "test": "releases::tests::items_stay_held_between_the_tag_and_the_last_stage",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-026",
      "requirement": "R-2",
      "test": "releases::tests::a_confirmation_records_who_when_and_the_note",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-026",
      "requirement": "R-2",
      "test": "local_mode::release_promote_note_is_kept_on_the_stage_change",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-026",
      "requirement": "R-3",
      "test": "releases::tests::the_last_stage_ships_the_release_and_moves_the_items",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-026",
      "requirement": "R-3",
      "test": "releases::tests::a_project_whose_tag_stage_is_last_ships_at_the_tag_as_before",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-026",
      "requirement": "R-4",
      "test": "releases::tests::the_plan_carries_the_tag_result",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-026",
      "requirement": "R-5",
      "test": "releases::tests::a_red_tag_result_withholds_the_next_stage",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-026",
      "requirement": "R-6",
      "test": "releases::tests::a_patch_from_a_red_tag_files_a_defect_and_supersedes_the_parent",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-026",
      "requirement": "R-6",
      "test": "local_mode::release_patch_from_a_failed_tag_result",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-026",
      "requirement": "R-7",
      "test": "local_mode::the_guard_refuses_release_confirmation_from_claude",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-026",
      "requirement": "R-8",
      "test": "releases::tests::a_project_whose_tag_stage_is_last_ships_at_the_tag_as_before",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-026",
      "requirement": "R-8",
      "test": "releases::tests::an_older_board_reads_without_change",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-026",
      "requirement": "R-9",
      "test": "tests::gate_text_names_no_ci_product",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-cli/src/main.rs"
      ]
    },
    {
      "code": "FTR-028",
      "requirement": "R-1",
      "test": "decisions::tests::a_decision_outside_the_projects_mode_is_refused",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-028",
      "requirement": "R-1",
      "test": "local_mode::a_verdict_from_a_claude_session_is_refused_by_core",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-028",
      "requirement": "R-2",
      "test": "decisions::tests::a_delegated_verdict_is_accepted_within_the_delegation_and_refused_outside_it",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-028",
      "requirement": "R-2",
      "test": "decisions::tests::claude_cannot_record_or_widen_a_delegation",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-028",
      "requirement": "R-2",
      "test": "decisions::tests::under_from_a_terminal_is_refused",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-028",
      "requirement": "R-2",
      "test": "tests::the_guard_refuses_claude_managing_decisions",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-cli/src/main.rs"
      ]
    },
    {
      "code": "FTR-028",
      "requirement": "R-3",
      "test": "decisions::tests::a_delegated_verdict_records_its_delegation",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-028",
      "requirement": "R-3",
      "test": "decisions_routes::delegated_decisions_are_listed_on_the_review_page_to_keep_or_undo",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-server/tests/decisions.rs"
      ]
    },
    {
      "code": "FTR-028",
      "requirement": "R-4",
      "test": "decisions::tests::switching_mode_lists_the_waiting_decisions_in_the_new_place",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-028",
      "requirement": "R-5",
      "test": "decisions::tests::setup_proposes_defaults_for_each_process",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-028",
      "requirement": "R-5",
      "test": "skill::tests::skill_proposes_delegations_at_setup",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-031",
      "requirement": "R-1",
      "test": "models::tests::milestones_list_newest_first_by_code",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-031",
      "requirement": "R-1",
      "test": "local_mode::milestone_list_is_newest_first_in_text_and_json",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-031",
      "requirement": "R-2",
      "test": "local_mode::milestone_list_oldest_first_gives_the_old_order",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-031",
      "requirement": "R-3",
      "test": "web::milestone_order",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-032",
      "requirement": "R-1",
      "test": "web check: the Unscheduled filter keeps only items with no sprint",
      "state": "green",
      "found": false,
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "FTR-032",
      "requirement": "R-2",
      "test": "web check: a project without sprints shows no Sprint filter",
      "state": "green",
      "found": false,
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "FTR-034",
      "requirement": "R-1",
      "test": "prepared::tests::claude_records_a_prepared_ci_result_with_its_run_link_commit_and_conclusion",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-034",
      "requirement": "R-1",
      "test": "prepared::tests::a_prepared_record_needs_a_source_and_known_fields",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-034",
      "requirement": "R-1",
      "test": "prepared::tests::sources_are_links_or_board_references_only",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-034",
      "requirement": "R-1",
      "test": "local_mode::prepare_gate_records_a_prepared_result_and_list_shows_it",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-034",
      "requirement": "R-2",
      "test": "web::prepared",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-034",
      "requirement": "R-3",
      "test": "confirming_a_prepared_record_makes_the_persons_record_and_keeps_the_prepared_one",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-034",
      "requirement": "R-3",
      "test": "prepared::tests::confirming_each_kind_makes_the_same_record_as_its_verdict_route",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-034",
      "requirement": "R-3",
      "test": "prepared::tests::only_a_kinds_editable_fields_can_be_changed_and_each_change_is_kept",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-034",
      "requirement": "R-3",
      "test": "prepared::tests::rejecting_keeps_the_record_and_makes_no_verdict",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-034",
      "requirement": "R-3",
      "test": "prepared::tests::a_newer_record_supersedes_an_open_one_and_a_decided_one_reads_stale",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-034",
      "requirement": "R-3",
      "test": "releases::tests::a_confirmed_prepared_promotion_records_what_was_checked",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-034",
      "requirement": "R-4",
      "test": "prepared::tests::claudes_confirmation_of_a_prepared_record_is_refused",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-034",
      "requirement": "R-4",
      "test": "origin::tests::claude_is_refused_every_verdict_and_a_person_none",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-034",
      "requirement": "R-4",
      "test": "the_guard_refuses_a_verdict_claude_would_record",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": [
        "api/crates/kanbanr-cli/src/main.rs"
      ]
    },
    {
      "code": "FTR-036",
      "requirement": "R-1",
      "test": "web::check_build_info_header_shows_the_running_version_and_commit",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-036",
      "requirement": "R-2",
      "test": "web::check_build_info_the_warning_names_both_versions",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-036",
      "requirement": "R-2",
      "test": "writer::tests::newer_compares_versions_then_commit_ancestry",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-036",
      "requirement": "R-2",
      "test": "writer::tests::stamping_only_moves_the_record_forward",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-036",
      "requirement": "R-2",
      "test": "writer::tests::writer_yaml_round_trips_and_keeps_unknown_fields",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-036",
      "requirement": "R-2",
      "test": "writer::tests::descends_reads_the_code_repository",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-036",
      "requirement": "R-2",
      "test": "local_mode::a_board_write_stamps_the_writer",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-037",
      "requirement": "R-5",
      "test": "prepared::tests::a_batch_of_results_is_confirmed_or_rejected_at_once",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-037",
      "requirement": "R-5",
      "test": "web::check_review_page_offers_one_click_for_a_batch",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FTR-037",
      "requirement": "R-6",
      "test": "evidence::tests::a_walkthrough_test_is_automated_evidence_not_a_manual_check",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-004",
      "requirement": "R-1",
      "test": "test_check_supply_chain::UnlockedCargoTests::an_unlocked_cargo_build_is_reported",
      "state": "green",
      "found": false,
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "MNT-004",
      "requirement": "R-1",
      "test": "test_check_supply_chain::UnlockedCargoTests::locked_and_exempt_commands_pass",
      "state": "green",
      "found": false,
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "MNT-004",
      "requirement": "R-1",
      "test": "test_check_supply_chain::RepoTests::this_repository_passes",
      "state": "green",
      "found": false,
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "MNT-004",
      "requirement": "R-2",
      "test": "test_check_supply_chain::NpmTests::npm_install_is_reported",
      "state": "green",
      "found": false,
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "MNT-004",
      "requirement": "R-2",
      "test": "test_check_supply_chain::NpmTests::npm_install_global_passes",
      "state": "green",
      "found": false,
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "MNT-004",
      "requirement": "R-3",
      "test": "test_check_supply_chain::SbomTests::a_valid_cyclonedx_file_passes",
      "state": "green",
      "found": false,
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "MNT-004",
      "requirement": "R-3",
      "test": "test_check_supply_chain::SbomTests::an_empty_or_wrong_format_sbom_is_rejected",
      "state": "green",
      "found": false,
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "MNT-004",
      "requirement": "R-3",
      "test": "test_check_supply_chain::WorkflowTests::release_workflow_builds_and_attaches_sboms",
      "state": "green",
      "found": false,
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "MNT-004",
      "requirement": "R-4",
      "test": "test_check_supply_chain::WorkflowTests::attestation_steps_are_pinned_and_switchable",
      "state": "green",
      "found": false,
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "MNT-004",
      "requirement": "R-5",
      "test": "test_check_supply_chain::WorkflowTests::image_push_carries_sbom_and_provenance",
      "state": "green",
      "found": false,
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "MNT-004",
      "requirement": "R-6",
      "test": "ci::supply-chain/The SBOMs build and are valid CycloneDX",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "MNT-004",
      "requirement": "R-7",
      "test": "integration::tests::host_port_is_read_from_docker_port_output",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-004",
      "requirement": "R-7",
      "test": "integration::tests::an_unreadable_docker_port_line_is_an_error",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-004",
      "requirement": "R-7",
      "test": "ci::supply-chain/cargo deny (licences, bans, sources, advisories)",
      "state": "planned",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "MNT-005",
      "requirement": "R-1",
      "test": "make ci (local release gate)",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "MNT-005",
      "requirement": "R-2",
      "test": "cargo deny check",
      "state": "green",
      "found": false,
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "MNT-006",
      "requirement": "R-1",
      "test": "test_ci_local.ImageBuild.test_the_gate_pulls_and_refreshes_the_package_layer",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-006",
      "requirement": "R-1",
      "test": "test_ci_local.ImageBuild.test_each_run_refreshes_with_a_new_value",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-006",
      "requirement": "R-1",
      "test": "test_ci_local.ImageBuild.test_the_dockerfile_declares_the_refresh_before_its_package_layer",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-006",
      "requirement": "R-2",
      "test": "write::tests::a_write_applied_from_a_directory_is_recorded_under_that_directory_scope",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-006",
      "requirement": "R-2",
      "test": "agentscope::tests::capture_runs_in_the_directory_the_payload_names",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-006",
      "requirement": "R-2",
      "test": "local_mode::capture_run_from_another_directory_commits_under_the_scope_of_the_payload_directory",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-006",
      "requirement": "R-3",
      "test": "test_ci_local.ScopedWrites.test_a_capture_record_with_the_trailer_passes",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-006",
      "requirement": "R-3",
      "test": "test_ci_local.ScopedWrites.test_an_unmarked_capture_record_still_fails",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-006",
      "requirement": "R-4",
      "test": "test_check_tracked_files.CheckTrackedFiles.test_a_tracked_orig_or_rej_is_refused_and_named",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-006",
      "requirement": "R-4",
      "test": "test_check_tracked_files.CheckTrackedFiles.test_untracked_and_ignored_leftovers_and_a_clean_tree_pass",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "MNT-008",
      "requirement": "R-1",
      "test": "readiness::tests::next_gate_holds_docs_folded_and_names_the_unbuilt_documents",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "SPK-001",
      "requirement": "R-1",
      "test": "position::tests::shared_file_cases_match",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "SPK-001",
      "requirement": "R-1",
      "test": "position::tests::shared_file_covers_required_cases",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "SPK-001",
      "requirement": "R-1",
      "test": "position::tests::hash_matches_spec_vector",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "SPK-001",
      "requirement": "R-1",
      "test": "position::tests::staging_alone_changes_nothing",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "SPK-001",
      "requirement": "R-1",
      "test": "position::tests::untracked_counts_ignored_does_not",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "SPK-001",
      "requirement": "R-1",
      "test": "position::tests::deleted_uses_dash",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "SPK-001",
      "requirement": "R-1",
      "test": "position::tests::mode_change_does_not_count",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "SPK-001",
      "requirement": "R-1",
      "test": "position::tests::unborn_head_has_no_commit",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "SPK-001",
      "requirement": "R-2",
      "test": "position::tests::read_at_serves_commit_disk_and_deleted",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "SPK-001",
      "requirement": "R-2",
      "test": "position::tests::read_at_refuses_a_moved_file",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "SPK-001",
      "requirement": "R-2",
      "test": "position::tests::tree_at_lists_the_position_not_the_disk",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "SPK-001",
      "requirement": "R-3",
      "test": "position::tests::view_id_matches_the_shared_vector",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "SPK-001",
      "requirement": "R-3",
      "test": "position::tests::text_roundtrip",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "SPK-001",
      "requirement": "R-3",
      "test": "position::tests::bad_text_is_error",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "SPK-001",
      "requirement": "R-4",
      "test": "views::tests::docs_view_repeats_and_moves_with_position",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "SPK-001",
      "requirement": "R-4",
      "test": "views::tests::docs_view_mermaid_passes_the_lint",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "SPK-001",
      "requirement": "R-5",
      "test": "views::tests::the_proof_table_shows_three_positions_each_repeating",
      "state": "green",
      "found": true,
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "SPK-001",
      "requirement": "R-6",
      "test": "position::tests::read_position_10k_files_is_measured",
      "state": "green",
      "found": false,
      "defined_at_rev": true,
      "elsewhere": []
    }
  ],
  "vanished": [
    {
      "code": "DEF-081",
      "requirement": "R-13",
      "test": "memo::tests::a_code_repository_read_is_restamped_by_its_head_and_every_thirty_seconds",
      "state": "green",
      "checked_rev": "f9c0dee",
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "DEF-010",
      "requirement": "R-1",
      "test": "help_prints_usage_and_runs_nothing",
      "state": "green",
      "checked_rev": "c11e05afafce287ff13c68080b1b7dd1e71004bb",
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "DEF-010",
      "requirement": "R-2",
      "test": "unknown_argument_is_refused_and_runs_nothing",
      "state": "green",
      "checked_rev": "c11e05afafce287ff13c68080b1b7dd1e71004bb",
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "DEF-010",
      "requirement": "R-3",
      "test": "ci_local_sh_passes_help_through",
      "state": "green",
      "checked_rev": "c11e05afafce287ff13c68080b1b7dd1e71004bb",
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "DOC-007",
      "requirement": "R-1",
      "test": "test_guides::PipelineTests::every_guide_with_releases_links_the_pipeline_page",
      "state": "green",
      "checked_rev": "e9fd65d367106e4e0df8a7517407f6de7922ee68",
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "DOC-007",
      "requirement": "R-2",
      "test": "test_guides::PipelineTests::the_pipeline_page_covers_each_topic",
      "state": "green",
      "checked_rev": "e9fd65d367106e4e0df8a7517407f6de7922ee68",
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "DOC-007",
      "requirement": "R-3",
      "test": "test_guides::WordingTests::no_guide_names_a_host",
      "state": "green",
      "checked_rev": "e9fd65d367106e4e0df8a7517407f6de7922ee68",
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "DOC-007",
      "requirement": "R-4",
      "test": "test_guides::ExampleTests::first_item_prompts_describe_a_person",
      "state": "green",
      "checked_rev": "e9fd65d367106e4e0df8a7517407f6de7922ee68",
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "DOC-007",
      "requirement": "R-4",
      "test": "test_guides::ExampleTests::every_with_claude_guide_explains_the_interface_question",
      "state": "green",
      "checked_rev": "e9fd65d367106e4e0df8a7517407f6de7922ee68",
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "DOC-007",
      "requirement": "R-5",
      "test": "test_guides::SkillTests::the_skill_asks_the_interface_question",
      "state": "green",
      "checked_rev": "e9fd65d367106e4e0df8a7517407f6de7922ee68",
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "DOC-007",
      "requirement": "R-6",
      "test": "test_guides::SkillTests::the_skill_designs_a_pipeline_in_the_guides_order",
      "state": "green",
      "checked_rev": "e9fd65d367106e4e0df8a7517407f6de7922ee68",
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "DOC-007",
      "requirement": "R-7",
      "test": "test_guides::PipelineTests::the_index_and_summary_list_the_pipeline_page",
      "state": "green",
      "checked_rev": "e9fd65d367106e4e0df8a7517407f6de7922ee68",
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "DOC-010",
      "requirement": "R-2",
      "test": "ProcessTests.every_sprint_guide_says_a_manual_check_comes_before_docs_folded",
      "state": "green",
      "checked_rev": "91bf20dea24562f8e6e5ca64d499d0724a8a76bd",
      "defined_at_rev": true,
      "elsewhere": []
    },
    {
      "code": "FEAT-117",
      "requirement": "R-2",
      "test": "doctor_is_phase_aware",
      "state": "green",
      "checked_rev": "",
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-178",
      "requirement": "R-1",
      "test": "release::ui_bundle_attached",
      "state": "green",
      "checked_rev": "",
      "defined_at_rev": null,
      "elsewhere": []
    },
    {
      "code": "FEAT-200",
      "requirement": "R-10",
      "test": "scripts/check-diagram-lint.mjs",
      "state": "green",
      "checked_rev": "4f6048988d74cc96b4617230590b502f8b3b2cd6",
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "FEAT-200",
      "requirement": "R-14",
      "test": "scripts/check-diagram-review.mjs",
      "state": "green",
      "checked_rev": "4f6048988d74cc96b4617230590b502f8b3b2cd6",
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "FEAT-200",
      "requirement": "R-18",
      "test": "diagrams_valid",
      "state": "green",
      "checked_rev": "4f6048988d74cc96b4617230590b502f8b3b2cd6",
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "FEAT-203",
      "requirement": "R-2",
      "test": "monitor_diagrams_render_with_pele",
      "state": "green",
      "checked_rev": "39c013b573becb23d56b0201057447ff03ff9e78",
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "FTR-032",
      "requirement": "R-1",
      "test": "web check: the Unscheduled filter keeps only items with no sprint",
      "state": "green",
      "checked_rev": "f2b4061",
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "FTR-032",
      "requirement": "R-2",
      "test": "web check: a project without sprints shows no Sprint filter",
      "state": "green",
      "checked_rev": "f2b4061",
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "MNT-004",
      "requirement": "R-1",
      "test": "test_check_supply_chain::UnlockedCargoTests::an_unlocked_cargo_build_is_reported",
      "state": "green",
      "checked_rev": "81b2477c0456a42d50c0a33776ee825f6c76c094",
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "MNT-004",
      "requirement": "R-1",
      "test": "test_check_supply_chain::UnlockedCargoTests::locked_and_exempt_commands_pass",
      "state": "green",
      "checked_rev": "81b2477c0456a42d50c0a33776ee825f6c76c094",
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "MNT-004",
      "requirement": "R-1",
      "test": "test_check_supply_chain::RepoTests::this_repository_passes",
      "state": "green",
      "checked_rev": "81b2477c0456a42d50c0a33776ee825f6c76c094",
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "MNT-004",
      "requirement": "R-2",
      "test": "test_check_supply_chain::NpmTests::npm_install_is_reported",
      "state": "green",
      "checked_rev": "81b2477c0456a42d50c0a33776ee825f6c76c094",
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "MNT-004",
      "requirement": "R-2",
      "test": "test_check_supply_chain::NpmTests::npm_install_global_passes",
      "state": "green",
      "checked_rev": "81b2477c0456a42d50c0a33776ee825f6c76c094",
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "MNT-004",
      "requirement": "R-3",
      "test": "test_check_supply_chain::SbomTests::a_valid_cyclonedx_file_passes",
      "state": "green",
      "checked_rev": "81b2477c0456a42d50c0a33776ee825f6c76c094",
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "MNT-004",
      "requirement": "R-3",
      "test": "test_check_supply_chain::SbomTests::an_empty_or_wrong_format_sbom_is_rejected",
      "state": "green",
      "checked_rev": "81b2477c0456a42d50c0a33776ee825f6c76c094",
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "MNT-004",
      "requirement": "R-3",
      "test": "test_check_supply_chain::WorkflowTests::release_workflow_builds_and_attaches_sboms",
      "state": "green",
      "checked_rev": "81b2477c0456a42d50c0a33776ee825f6c76c094",
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "MNT-004",
      "requirement": "R-4",
      "test": "test_check_supply_chain::WorkflowTests::attestation_steps_are_pinned_and_switchable",
      "state": "green",
      "checked_rev": "81b2477c0456a42d50c0a33776ee825f6c76c094",
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "MNT-004",
      "requirement": "R-5",
      "test": "test_check_supply_chain::WorkflowTests::image_push_carries_sbom_and_provenance",
      "state": "green",
      "checked_rev": "81b2477c0456a42d50c0a33776ee825f6c76c094",
      "defined_at_rev": false,
      "elsewhere": []
    },
    {
      "code": "SPK-001",
      "requirement": "R-6",
      "test": "position::tests::read_position_10k_files_is_measured",
      "state": "green",
      "checked_rev": "3bdeffb",
      "defined_at_rev": true,
      "elsewhere": []
    }
  ],
  "misattributed": [
    {
      "code": "DEF-089",
      "requirement": "R-3",
      "test": "web::check_review_page_shows_a_results_check_id",
      "checked_rev": "981eec4faea4",
      "why": "NotDefinedAtRevision",
      "behind": 876
    },
    {
      "code": "DEF-089",
      "requirement": "R-5",
      "test": "web::check_review_page_shows_a_results_check_id",
      "checked_rev": "981eec4faea4",
      "why": "NotDefinedAtRevision",
      "behind": 876
    },
    {
      "code": "MNT-007",
      "requirement": "R-2",
      "test": "test_pipeline_practices.BuildEnvironment.test_every_compiling_job_sets_the_ci_build_environment",
      "checked_rev": "981eec4faea4",
      "why": "NotDefinedAtRevision",
      "behind": 876
    },
    {
      "code": "MNT-007",
      "requirement": "R-2",
      "test": "test_pipeline_practices.Timeouts.test_every_job_has_a_timeout_and_compiling_jobs_get_sixty_minutes",
      "checked_rev": "981eec4faea4",
      "why": "NotDefinedAtRevision",
      "behind": 876
    },
    {
      "code": "MNT-007",
      "requirement": "R-3",
      "test": "test_pipeline_practices.Cache.test_rust_cache_saves_only_from_main_under_a_shared_key",
      "checked_rev": "981eec4faea4",
      "why": "NotDefinedAtRevision",
      "behind": 876
    },
    {
      "code": "MNT-007",
      "requirement": "R-7",
      "test": "test_pipeline_practices.Toolchain.test_every_workflow_and_the_dockerfile_name_the_pinned_toolchain",
      "checked_rev": "981eec4faea4",
      "why": "NotDefinedAtRevision",
      "behind": 876
    },
    {
      "code": "MNT-007",
      "requirement": "R-9",
      "test": "test_pipeline_practices.Release.test_the_release_has_its_own_concurrency_group_and_a_layer_cache",
      "checked_rev": "981eec4faea4",
      "why": "NotDefinedAtRevision",
      "behind": 876
    },
    {
      "code": "MNT-010",
      "requirement": "R-1",
      "test": "test_pipeline_practices.Tests.test_ci_make_test_and_make_ci_run_the_one_test_script",
      "checked_rev": "981eec4faea4",
      "why": "NotDefinedAtRevision",
      "behind": 876
    },
    {
      "code": "MNT-010",
      "requirement": "R-4",
      "test": "test_pipeline_practices.Tests.test_nextest_config_writes_junit_names_slow_tests_and_never_fails_fast",
      "checked_rev": "981eec4faea4",
      "why": "NotDefinedAtRevision",
      "behind": 876
    },
    {
      "code": "MNT-010",
      "requirement": "R-5",
      "test": "test_pipeline_practices.Tests.test_ci_installs_a_pinned_nextest_checks_and_uploads_each_systems_junit_report",
      "checked_rev": "981eec4faea4",
      "why": "NotDefinedAtRevision",
      "behind": 876
    },
    {
      "code": "MNT-014",
      "requirement": "R-3",
      "test": "git::perf::board_read_on_ten_thousand_commits",
      "checked_rev": "981eec4faea4",
      "why": "NotDefinedAtRevision",
      "behind": 876
    },
    {
      "code": "MNT-019",
      "requirement": "R-5",
      "test": "test_docs_layout.TestLayout.test_summary_paths_match_the_pre_rename_summary",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "DEF-001",
      "requirement": "R-3",
      "test": "cli_release_redate",
      "checked_rev": "1138833941f4",
      "why": "NotDefinedAtRevision",
      "behind": 1513
    },
    {
      "code": "DEF-007",
      "requirement": "R-1",
      "test": "start_refused_by_its_gate_makes_no_branch",
      "checked_rev": "1138833941f4",
      "why": "NotDefinedAtRevision",
      "behind": 1513
    },
    {
      "code": "DEF-007",
      "requirement": "R-2",
      "test": "start_with_override_still_branches",
      "checked_rev": "1138833941f4",
      "why": "NotDefinedAtRevision",
      "behind": 1513
    },
    {
      "code": "DEF-009",
      "requirement": "R-2",
      "test": "why_json_names_the_requirement_and_goal",
      "checked_rev": "1138833941f4",
      "why": "NotDefinedAtRevision",
      "behind": 1513
    },
    {
      "code": "DEF-009",
      "requirement": "R-4",
      "test": "every_read_command_prints_json_with_the_flag",
      "checked_rev": "1138833941f4",
      "why": "NotDefinedAtRevision",
      "behind": 1513
    },
    {
      "code": "DEF-011",
      "requirement": "R-1",
      "test": "why_names_the_branch_item_for_an_uncommitted_line",
      "checked_rev": "1138833941f4",
      "why": "NotDefinedAtRevision",
      "behind": 1513
    },
    {
      "code": "DEF-011",
      "requirement": "R-2",
      "test": "why_says_uncommitted_when_no_branch_names_an_item",
      "checked_rev": "1138833941f4",
      "why": "NotDefinedAtRevision",
      "behind": 1513
    },
    {
      "code": "DEF-011",
      "requirement": "R-4",
      "test": "why_still_reports_a_committed_orphan_line",
      "checked_rev": "1138833941f4",
      "why": "NotDefinedAtRevision",
      "behind": 1513
    },
    {
      "code": "DEF-022",
      "requirement": "R-4",
      "test": "review::perf::review_on_a_board_with_many_commits_and_doc_refs",
      "checked_rev": "1138833941f4",
      "why": "NotDefinedAtRevision",
      "behind": 1513
    },
    {
      "code": "DEF-036",
      "requirement": "R-1",
      "test": "release_notes_survive_a_notes_path_change",
      "checked_rev": "1138833941f4",
      "why": "NotDefinedAtRevision",
      "behind": 1513
    },
    {
      "code": "FEAT-094",
      "requirement": "R-1",
      "test": "scm::tests::the_guard_lets_a_merge_be_completed",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-103",
      "requirement": "R-1",
      "test": "cli_reads_in_an_untracked_folder_create_nothing",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-103",
      "requirement": "R-2",
      "test": "cli_reads_in_an_untracked_folder_create_nothing",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-104",
      "requirement": "R-1",
      "test": "open_hint_names_the_built_in_monitor",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-105",
      "requirement": "R-1",
      "test": "scm::tests::an_unborn_head_is_the_default_branch",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-109",
      "requirement": "R-1",
      "test": "the_review_queue_lists_work_finished_without_agreement",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-111",
      "requirement": "R-1",
      "test": "tests::the_docs_guard_ignores_paths_outside_the_repo",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-111",
      "requirement": "R-2",
      "test": "tests::the_docs_guard_suggests_a_usable_board_path",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-112",
      "requirement": "R-1",
      "test": "readiness_is_one_answer_across_surfaces",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-112",
      "requirement": "R-2",
      "test": "readiness_golden_matches_legacy_reports",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-113",
      "requirement": "R-1",
      "test": "gates_block_and_list_what_is_missing",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-113",
      "requirement": "R-2",
      "test": "gates_warn_and_move",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-113",
      "requirement": "R-3",
      "test": "an_override_is_recorded_in_history",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-113",
      "requirement": "R-4",
      "test": "effective_gates_reproduce_the_legacy_gate",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-113",
      "requirement": "R-5",
      "test": "unknown_gate_names_are_rejected",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-114",
      "requirement": "R-1",
      "test": "signoffs_are_recorded_with_identity_and_revision",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-114",
      "requirement": "R-2",
      "test": "a_signoff_lapses_when_the_definition_changes",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-114",
      "requirement": "R-3",
      "test": "a_signoff_needs_an_identity",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-115",
      "requirement": "R-2",
      "test": "finish_reaches_a_terminal_through_an_allowed_edge",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-115",
      "requirement": "R-3",
      "test": "auto_advance_respects_the_gate",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-116",
      "requirement": "R-1",
      "test": "presets_apply_with_their_gates",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-116",
      "requirement": "R-2",
      "test": "an_unknown_preset_is_refused",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-116",
      "requirement": "R-3",
      "test": "workflow_files_round_trip",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-119",
      "requirement": "R-1",
      "test": "closing_a_sprint_carries_unfinished_work",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-119",
      "requirement": "R-2",
      "test": "burndown_is_derived_from_history",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-119",
      "requirement": "R-3",
      "test": "sprint_planning_warns_over_capacity",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-119",
      "requirement": "R-4",
      "test": "burn_rate_reports_only_where_sprints_are_on",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-120",
      "requirement": "R-1",
      "test": "a_cut_ships_only_what_is_done",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-120",
      "requirement": "R-2",
      "test": "a_cut_writes_release_notes",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-120",
      "requirement": "R-3",
      "test": "a_cut_carries_unfinished_items",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-120",
      "requirement": "R-4",
      "test": "releases_only_where_switched_on",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-121",
      "requirement": "R-1",
      "test": "the_estimate_unit_drives_capacity_and_checks",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-121",
      "requirement": "R-2",
      "test": "cadence_capabilities_are_off_unless_switched_on",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-122",
      "requirement": "R-2",
      "test": "scrum_refuses_work_outside_the_sprint",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-122",
      "requirement": "R-3",
      "test": "presets_set_the_cadence_switches",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-129",
      "requirement": "R-2",
      "test": "tests::the_docs_guard_follows_a_symlinked_folder",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-162",
      "requirement": "R-1",
      "test": "timestamps_with_different_fraction_lengths_order_by_instant",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-167",
      "requirement": "R-1",
      "test": "concurrent_installs_do_not_share_a_download_folder",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-168",
      "requirement": "R-2",
      "test": "one_validator_refuses_what_the_store_refused",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-168",
      "requirement": "R-3",
      "test": "every_check_is_listed_with_a_description",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-168",
      "requirement": "R-3",
      "test": "the_guides_check_table_matches_process_checks",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-169",
      "requirement": "R-1",
      "test": "save_keeps_the_process_where_chosen_and_versions_changes",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-169",
      "requirement": "R-2",
      "test": "a_name_resolves_board_then_personal_then_builtin",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-169",
      "requirement": "R-4",
      "test": "applying_a_named_process_records_where_it_came_from",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-169",
      "requirement": "R-5",
      "test": "the_personal_folder_is_never_a_marker",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-170",
      "requirement": "R-1",
      "test": "doctor_reports_a_newer_or_edited_process",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-170",
      "requirement": "R-2",
      "test": "process_diff_names_what_changed",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-170",
      "requirement": "R-3",
      "test": "update_applies_on_request_and_keeps_occupied_statuses",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-178",
      "requirement": "R-2",
      "test": "web::api_base_url_configurable",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-178",
      "requirement": "R-3",
      "test": "web::standalone_is_read_only",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-182",
      "requirement": "R-1",
      "test": "signoff_withdraw_stops_counting",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-182",
      "requirement": "R-2",
      "test": "signoff_withdraw_requires_reason",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-182",
      "requirement": "R-3",
      "test": "review_offers_only_next_stage_signoffs",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-182",
      "requirement": "R-4",
      "test": "review_offers_signoff_only_when_requires_met",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-182",
      "requirement": "R-5",
      "test": "unapprove_requires_reason",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-183",
      "requirement": "R-1",
      "test": "release_stage_recorded_with_history",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-183",
      "requirement": "R-4",
      "test": "promote_production_refuses_unclean_merge",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-183",
      "requirement": "R-5",
      "test": "promote_back_requires_reason_and_not_from_production",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-184",
      "requirement": "R-2",
      "test": "patch_release_notes_show_parent_and_additions",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-184",
      "requirement": "R-4",
      "test": "promote_without_branch_makes_it_first",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-185",
      "requirement": "R-1",
      "test": "review_queue_asks_release_for_ready_item",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-188",
      "requirement": "R-1",
      "test": "roles_assigned_once",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-188",
      "requirement": "R-2",
      "test": "presets_declare_roles",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-188",
      "requirement": "R-3",
      "test": "role_addressed_gates_apply",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-188",
      "requirement": "R-4",
      "test": "duplicate_role_refused",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-189",
      "requirement": "R-1",
      "test": "git_model_follows_cadence",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-189",
      "requirement": "R-5",
      "test": "git_model_never_pushes",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-190",
      "requirement": "R-3",
      "test": "carry_over_catch_up_merge",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-193",
      "requirement": "R-1",
      "test": "presets_include_method_gates",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-195",
      "requirement": "R-2",
      "test": "tests_run_inside_the_fence",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-196",
      "requirement": "R-1",
      "test": "project_delete_leaves_no_folder",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FEAT-216",
      "requirement": "R-2",
      "test": "saving_notes_moves_main_that_holds_the_release",
      "checked_rev": "",
      "why": "NoRevision",
      "behind": null
    },
    {
      "code": "FTR-013",
      "requirement": "R-10",
      "test": "docdrift::perf::one_item_on_a_long_history",
      "checked_rev": "1138833941f4",
      "why": "NotDefinedAtRevision",
      "behind": 1513
    }
  ],
  "never_run": [
    {
      "code": "FEAT-074",
      "requirement": "R-1",
      "test": "portfolio::tests::a_workspace_spans_the_boards_it_names",
      "state": "planned",
      "written": false
    },
    {
      "code": "FEAT-074",
      "requirement": "R-1",
      "test": "cli_workspace_spans_two_boards",
      "state": "planned",
      "written": false
    },
    {
      "code": "FEAT-074",
      "requirement": "R-2",
      "test": "portfolio::tests::a_workspace_spans_the_boards_it_names",
      "state": "planned",
      "written": false
    },
    {
      "code": "FEAT-074",
      "requirement": "R-3",
      "test": "doctor::tests::a_reference_outside_the_workspace_is_unverifiable_not_broken",
      "state": "planned",
      "written": false
    },
    {
      "code": "FEAT-074",
      "requirement": "R-4",
      "test": "tests::a_dependency_the_workspace_cannot_see_is_refused_by_default",
      "state": "planned",
      "written": false
    },
    {
      "code": "FEAT-074",
      "requirement": "R-5",
      "test": "cli_workspace_spans_two_boards",
      "state": "planned",
      "written": false
    },
    {
      "code": "FEAT-074",
      "requirement": "R-6",
      "test": "cli_workspace_spans_two_boards",
      "state": "planned",
      "written": false
    },
    {
      "code": "DEF-121",
      "requirement": "R-1",
      "test": "review::tests::a_row_held_by_the_agent_is_not_listed_or_counted",
      "state": "planned",
      "written": false
    },
    {
      "code": "DEF-121",
      "requirement": "R-2",
      "test": "review::tests::a_manual_check_not_yet_open_is_not_listed_or_counted",
      "state": "planned",
      "written": false
    },
    {
      "code": "DEF-122",
      "requirement": "R-1",
      "test": "build::tests::the_task_tier_base_is_the_merge_base_with_the_line",
      "state": "planned",
      "written": false
    },
    {
      "code": "DEF-122",
      "requirement": "R-2",
      "test": "build::tests::an_unprepared_check_is_not_run_rather_than_failed",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-067",
      "requirement": "R-1",
      "test": "steps::tests::a_step_is_appended_to_its_scopes_pending_file_and_flushed_to_disk",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-067",
      "requirement": "R-1",
      "test": "local_mode::step_records_a_pending_step_and_commits_nothing",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-067",
      "requirement": "R-2",
      "test": "steps::tests::a_step_text_is_one_line_of_at_most_200_characters",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-067",
      "requirement": "R-2",
      "test": "agentscope::tests::a_live_scope_may_record_steps_for_itself_only",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-067",
      "requirement": "R-2",
      "test": "local_mode::step_outside_a_scope_is_refused",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-067",
      "requirement": "R-3",
      "test": "now::tests::every_live_scope_is_listed_with_its_last_step",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-067",
      "requirement": "R-3",
      "test": "now::tests::a_scope_with_no_step_reads_from_its_claim",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-067",
      "requirement": "R-3",
      "test": "agentscope::tests::a_claim_records_the_agents_identity_when_known",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-067",
      "requirement": "R-4",
      "test": "now::tests::a_quiet_scope_past_the_threshold_reads_as_stalled",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-067",
      "requirement": "R-4",
      "test": "now::tests::a_scope_holding_or_waiting_for_a_build_slot_is_building_not_stalled",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-067",
      "requirement": "R-4",
      "test": "web::check_now_agent_turns_stalled_on_the_clock",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-067",
      "requirement": "R-5",
      "test": "steps::tests::recent_reads_only_the_days_since_the_oldest_live_claim_and_the_pending_files",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-067",
      "requirement": "R-6",
      "test": "buildrun::tests::a_scoped_build_records_its_wait_and_result_as_steps",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-067",
      "requirement": "R-7",
      "test": "watcher::tests::a_pending_step_bumps_only_the_live_generation",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-067",
      "requirement": "R-7",
      "test": "view_daemon::a_step_reaches_the_now_route_within_one_watcher_pass",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-067",
      "requirement": "R-8",
      "test": "local_mode::now_prints_each_live_agent_and_its_last_step",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-067",
      "requirement": "R-8",
      "test": "view_daemon::now_json_matches_the_daemon_route",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-067",
      "requirement": "R-9",
      "test": "recover::tests::the_brief_names_stalled_agents",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-067",
      "requirement": "R-10",
      "test": "web::check_now_agents_panel_rows",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-067",
      "requirement": "R-10",
      "test": "web::check_now_agents_offer_no_action",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-067",
      "requirement": "R-11",
      "test": "web::check_now_reads_an_older_daemon",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-067",
      "requirement": "R-12",
      "test": "now::tests::agents_are_computed_within_budget",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-067",
      "requirement": "R-12",
      "test": "steps::tests::a_flush_of_a_tasks_steps_meets_its_budget",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-067",
      "requirement": "R-13",
      "test": "steps::tests::a_flush_moves_pending_steps_into_their_day_files_once",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-067",
      "requirement": "R-13",
      "test": "steps::tests::a_flush_that_dies_before_its_commit_loses_no_step",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-067",
      "requirement": "R-13",
      "test": "steps::tests::a_flush_repeated_after_its_commit_records_nothing_twice",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-067",
      "requirement": "R-13",
      "test": "local_mode::completing_the_task_commits_its_steps_in_the_same_commit",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-067",
      "requirement": "R-13",
      "test": "local_mode::an_expired_scopes_pending_steps_are_committed_by_the_next_write",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-067",
      "requirement": "R-14",
      "test": "steps::tests::a_pending_step_file_is_not_a_board_change",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-067",
      "requirement": "R-14",
      "test": "writejournal::tests::recovery_leaves_pending_steps_alone",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-067",
      "requirement": "R-14",
      "test": "write::tests::a_pending_step_file_never_refuses_a_scoped_write",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-067",
      "requirement": "R-15",
      "test": "doctor::tests::a_dead_scopes_pending_steps_are_named_and_fixed",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-067",
      "requirement": "R-15",
      "test": "local_mode::check_names_pending_steps_left_by_a_dead_scope",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-067",
      "requirement": "R-16",
      "test": "web::check_now_agents_summary_names_moving_building_and_stalled",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-068",
      "requirement": "R-1",
      "test": "now::tests::status_counts_match_the_flow_plan_and_task_log",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-068",
      "requirement": "R-1",
      "test": "now::tests::the_status_scope_is_the_sprint_else_the_release_else_the_open_board",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-068",
      "requirement": "R-2",
      "test": "now::tests::left_is_zero_exactly_when_every_agent_task_is_completed",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-068",
      "requirement": "R-3",
      "test": "now::tests::status_names_the_critical_path_its_length_and_next_task",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-068",
      "requirement": "R-4",
      "test": "now::tests::what_blocks_parallelism_is_grouped_by_reason",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-068",
      "requirement": "R-5",
      "test": "now::tests::items_not_started_and_untasked_are_named",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-068",
      "requirement": "R-6",
      "test": "now::tests::what_waits_on_the_person_joins_attention_and_gated_tasks",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-068",
      "requirement": "R-7",
      "test": "now::tests::the_bound_is_the_first_that_binds_in_principle_order",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-068",
      "requirement": "R-7",
      "test": "now::tests::each_bound_names_its_number_and_link",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-068",
      "requirement": "R-8",
      "test": "now::tests::the_now_answer_holds_no_date_a_person_did_not_set",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-068",
      "requirement": "R-8",
      "test": "web::check_now_shows_no_unset_date",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-068",
      "requirement": "R-9",
      "test": "web::check_now_bound_leads_the_surface",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-068",
      "requirement": "R-9",
      "test": "web::check_now_every_number_is_a_link",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-068",
      "requirement": "R-10",
      "test": "local_mode::status_prints_the_sprint_in_agent_hours",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-068",
      "requirement": "R-11",
      "test": "recover::tests::the_brief_leads_with_the_bound",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-068",
      "requirement": "R-12",
      "test": "now::tests::an_unreadable_part_is_named_and_its_bound_left_out",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-068",
      "requirement": "R-13",
      "test": "view_daemon::the_now_read_meets_its_budget",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-068",
      "requirement": "R-13",
      "test": "monitor_reads::the_now_read_stays_within_its_byte_budget",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-068",
      "requirement": "R-14",
      "test": "web::check_now_is_keyboard_and_screen_reader_friendly",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-068",
      "requirement": "R-14",
      "test": "web::check_ui_uses_tokens_only",
      "state": "planned",
      "written": true
    },
    {
      "code": "FTR-068",
      "requirement": "R-14",
      "test": "web::check_contrast_pairs",
      "state": "planned",
      "written": true
    },
    {
      "code": "FTR-068",
      "requirement": "R-16",
      "test": "budget::tests::the_budget_counts_decisions_failing_guards_and_ending_delegations",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-068",
      "requirement": "R-16",
      "test": "budget::tests::delegated_verdicts_and_health_alerts_never_count",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-068",
      "requirement": "R-17",
      "test": "budget::tests::the_cap_is_set_else_calibrated_from_sittings_else_15",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-068",
      "requirement": "R-17",
      "test": "budget::tests::a_sitting_ends_after_45_minutes_without_a_verdict",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-068",
      "requirement": "R-18",
      "test": "write::tests::an_agents_write_that_adds_a_decision_is_refused_over_the_cap",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-068",
      "requirement": "R-18",
      "test": "write::tests::the_persons_writes_and_verdicts_are_never_held_by_the_budget",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-068",
      "requirement": "R-18",
      "test": "local_mode::over_the_cap_a_definition_put_up_for_approval_is_refused_naming_the_cap",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-068",
      "requirement": "R-19",
      "test": "recover::tests::the_brief_says_when_the_budget_is_full",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-068",
      "requirement": "R-19",
      "test": "local_mode::ready_over_the_cap_lists_verdict_free_work_first",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-068",
      "requirement": "R-20",
      "test": "web::check_now_budget_meter_shows_open_against_the_cap",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-068",
      "requirement": "R-20",
      "test": "web::check_now_page_mounts_bound_budget_status_and_summaries",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-069",
      "requirement": "R-1",
      "test": "clarifications::tests::a_decision_is_appended_with_who_role_task_commits_and_design_rev",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-069",
      "requirement": "R-1",
      "test": "clarifications::tests::entries_are_never_rewritten_and_ids_never_reused",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-069",
      "requirement": "R-1",
      "test": "local_mode::decide_records_a_clarification_on_the_item",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-069",
      "requirement": "R-2",
      "test": "clarifications::tests::an_answer_or_an_acceptance_joins_its_question",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-069",
      "requirement": "R-2",
      "test": "agentscope::tests::a_build_scope_may_ask_on_its_own_item_only",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-069",
      "requirement": "R-3",
      "test": "local_mode::a_build_agent_asks_but_cannot_decide_or_fold",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-069",
      "requirement": "R-4",
      "test": "clarifications::tests::fold_needs_a_design_change_since_the_decision",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-069",
      "requirement": "R-4",
      "test": "clarifications::tests::no_design_change_needs_a_reason",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-069",
      "requirement": "R-4",
      "test": "clarifications::tests::an_open_question_cannot_be_folded",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-069",
      "requirement": "R-5",
      "test": "clarifications::tests::the_docs_folded_signoff_is_held_while_one_is_unfolded",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-069",
      "requirement": "R-5",
      "test": "readiness::tests::clarifications_folded_is_judged_where_docs_updated_is_asked",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-069",
      "requirement": "R-6",
      "test": "local_mode::why_names_the_clarifications_of_the_commit_and_its_task",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-069",
      "requirement": "R-7",
      "test": "local_mode::recover_names_open_build_questions",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-069",
      "requirement": "R-8",
      "test": "dispatch::tests::the_clarifications_route_filters_by_item_and_state",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-069",
      "requirement": "R-8",
      "test": "batch::tests::clarification_ops_apply_in_one_call_under_the_same_rules",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-069",
      "requirement": "R-9",
      "test": "web::check_clarifications_list_says_state_who_and_why",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-069",
      "requirement": "R-9",
      "test": "web::check_clarifications_are_read_through_the_cache_by_tag",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-069",
      "requirement": "R-9",
      "test": "watcher::tests::clarification_files_carry_the_clarifications_tag",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-069",
      "requirement": "R-10",
      "test": "clarifications::tests::a_referred_question_waits_on_the_person",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-069",
      "requirement": "R-10",
      "test": "attention::tests::questions_waiting_on_the_person_count_and_others_do_not",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-069",
      "requirement": "R-10",
      "test": "web::check_inbox_agent_questions_group_shows_only_while_one_waits",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-069",
      "requirement": "R-11",
      "test": "review_groups::the_person_accepts_an_agents_reading_from_the_inbox",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-069",
      "requirement": "R-11",
      "test": "clarifications::tests::a_question_referred_to_the_person_is_not_the_coordinators_to_decide",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-069",
      "requirement": "R-12",
      "test": "monitor_reads::the_clarification_reads_stay_within_their_budget",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-070",
      "requirement": "R-1",
      "test": "handbacks::tests::a_handback_gathers_the_scopes_commits_board_writes_tests_tasks_and_questions",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-070",
      "requirement": "R-1",
      "test": "local_mode::a_build_agent_hands_back_from_its_worktree",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-070",
      "requirement": "R-1",
      "test": "handbacks::tests::a_handback_commits_the_scopes_pending_steps_with_it",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-070",
      "requirement": "R-2",
      "test": "handbacks::tests::files_outside_the_tasks_footprints_are_named",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-070",
      "requirement": "R-3",
      "test": "handbacks::tests::red_first_evidence_comes_from_steps_builds_or_the_agents_word",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-070",
      "requirement": "R-4",
      "test": "handbacks::tests::the_agents_words_and_proposals_are_kept_as_given",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-070",
      "requirement": "R-5",
      "test": "handbacks::tests::a_refused_test_record_becomes_a_proposal_to_add_the_test",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-070",
      "requirement": "R-5",
      "test": "handbacks::tests::a_refused_doc_write_becomes_a_doc_proposal_with_its_content",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-070",
      "requirement": "R-6",
      "test": "local_mode::a_handback_outside_a_scope_is_refused",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-070",
      "requirement": "R-6",
      "test": "handbacks::tests::a_handback_is_written_once_and_never_rewritten",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-070",
      "requirement": "R-7",
      "test": "handbacks::tests::applying_a_doc_proposal_writes_the_doc_and_closes_it",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-070",
      "requirement": "R-7",
      "test": "handbacks::tests::applying_a_test_proposal_adds_the_test_and_records_its_result",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-070",
      "requirement": "R-7",
      "test": "handbacks::tests::a_doc_changed_since_the_proposal_is_not_overwritten",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-070",
      "requirement": "R-7",
      "test": "handbacks::tests::a_proposal_not_accepted_is_not_applied_by_an_agent",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-070",
      "requirement": "R-7",
      "test": "review_groups::the_person_accepts_a_proposal_from_the_inbox",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-070",
      "requirement": "R-8",
      "test": "local_mode::a_build_agent_cannot_apply_a_proposal",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-070",
      "requirement": "R-9",
      "test": "dispatch::tests::the_handback_routes_list_summaries_and_serve_one",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-070",
      "requirement": "R-9",
      "test": "attention::tests::open_proposals_are_counted_decisions_of_the_person",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-070",
      "requirement": "R-10",
      "test": "web::check_handback_card_links_and_says_what_is_missing",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-070",
      "requirement": "R-10",
      "test": "web::check_handbacks_are_read_through_the_cache_by_tag",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-070",
      "requirement": "R-10",
      "test": "watcher::tests::handback_files_carry_the_handbacks_and_item_tags",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-070",
      "requirement": "R-11",
      "test": "handbacks::tests::gathering_a_long_lane_stays_within_budget",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-070",
      "requirement": "R-11",
      "test": "monitor_reads::the_handback_list_stays_within_its_budget",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-071",
      "requirement": "R-1",
      "test": "buildplan::tests::a_check_names_its_gate_key_from_its_crates_or_script",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-071",
      "requirement": "R-1",
      "test": "buildrun::tests::a_run_records_the_worktrees_commit_and_whether_it_was_dirty",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-071",
      "requirement": "R-2",
      "test": "line::tests::a_red_gate_stays_red_until_a_newer_commit_is_green",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-071",
      "requirement": "R-2",
      "test": "line::tests::a_run_at_an_older_commit_or_a_dirty_tree_does_not_count",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-071",
      "requirement": "R-3",
      "test": "line::tests::a_docs_or_test_only_change_keeps_the_green_valid",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-071",
      "requirement": "R-3",
      "test": "line::tests::a_shipped_code_change_marks_the_green_stale",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-071",
      "requirement": "R-3",
      "test": "config::tests::gate_test_patterns_default_and_validate",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-071",
      "requirement": "R-4",
      "test": "line::tests::recorded_gate_results_join_the_line_gates",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-071",
      "requirement": "R-5",
      "test": "line::tests::merges_name_their_item_branch_queue_entry_and_fast_path",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-071",
      "requirement": "R-5",
      "test": "line::tests::a_merge_that_resolved_a_conflict_names_its_files",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-071",
      "requirement": "R-6",
      "test": "line::tests::open_conflicts_come_from_the_queue_and_a_line_worktree_mid_merge",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-071",
      "requirement": "R-7",
      "test": "line::tests::a_break_names_the_merges_between_green_and_red",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-071",
      "requirement": "R-8",
      "test": "local_mode::build_line_json_matches_the_route",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-071",
      "requirement": "R-8",
      "test": "dispatch::tests::the_line_route_says_what_it_could_not_read",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-071",
      "requirement": "R-8",
      "test": "memo::tests::the_line_is_never_memoised",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-071",
      "requirement": "R-9",
      "test": "line::tests::a_red_gate_leads_the_headline_with_its_suspects",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-071",
      "requirement": "R-9",
      "test": "attention::tests::a_red_line_gate_never_reaches_attention",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-071",
      "requirement": "R-9",
      "test": "web::check_line_indicator_is_an_interrupt_while_a_gate_is_red",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-071",
      "requirement": "R-10",
      "test": "web::check_line_panel_says_each_gates_state_in_words",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-071",
      "requirement": "R-10",
      "test": "web::check_line_is_read_through_the_cache_by_tag",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-071",
      "requirement": "R-11",
      "test": "line::tests::the_line_state_loads_within_budget",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-072",
      "requirement": "R-1",
      "test": "machine::tests::a_slot_held_by_a_process_that_is_not_a_build_is_found",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-072",
      "requirement": "R-1",
      "test": "machine::tests::the_probe_takes_no_slot_lock_and_removes_nothing",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-072",
      "requirement": "R-2",
      "test": "health::tests::a_slot_held_with_nothing_building_raises_its_alert",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-072",
      "requirement": "R-2",
      "test": "local_mode::build_status_flags_a_slot_held_with_nothing_building",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-072",
      "requirement": "R-3",
      "test": "health::tests::memory_disk_and_load_past_their_limits_raise_alerts",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-072",
      "requirement": "R-4",
      "test": "health::tests::a_stalled_agent_raises_an_alert_naming_its_scope",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-072",
      "requirement": "R-5",
      "test": "health::tests::a_board_dirty_for_longer_than_a_minute_raises_an_alert",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-072",
      "requirement": "R-5",
      "test": "health::tests::a_pending_step_file_never_raises_board_dirty",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-072",
      "requirement": "R-6",
      "test": "health::tests::clearing_the_condition_clears_the_alert",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-072",
      "requirement": "R-7",
      "test": "health::tests::a_normal_build_raises_no_alert",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-072",
      "requirement": "R-8",
      "test": "health::tests::every_alert_names_its_cause_and_a_safe_action",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-072",
      "requirement": "R-9",
      "test": "attention::tests::open_alerts_never_reach_attention",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-072",
      "requirement": "R-9",
      "test": "recover::tests::the_brief_leads_with_open_alerts",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-072",
      "requirement": "R-9",
      "test": "web::check_run_indicator_follows_open_alerts",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-072",
      "requirement": "R-10",
      "test": "background::tests::an_alert_opening_or_clearing_sends_the_machine_slice",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-072",
      "requirement": "R-10",
      "test": "memo::tests::a_machine_change_restamps_only_the_reads_that_look_at_it",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-072",
      "requirement": "R-11",
      "test": "local_mode::now_follow_prints_an_alert_when_it_opens_and_when_it_clears",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-072",
      "requirement": "R-12",
      "test": "web::check_now_alert_cards_and_quiet_when_well",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-072",
      "requirement": "R-12",
      "test": "web::check_now_alerts_summary_is_one_line_and_quiet_when_well",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-072",
      "requirement": "R-13",
      "test": "health::tests::alerts_show_no_absolute_path_or_full_command",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-072",
      "requirement": "R-14",
      "test": "machine::tests::the_probe_and_alerts_meet_their_budget",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-073",
      "requirement": "R-1",
      "test": "guards::tests::every_guard_names_at_least_one_test_that_exists",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-073",
      "requirement": "R-1",
      "test": "guards::tests::every_refusal_wording_is_one_the_code_uses",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-073",
      "requirement": "R-1",
      "test": "guards::tests::a_result_for_a_test_its_requirement_does_not_name_is_refused",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-073",
      "requirement": "R-2",
      "test": "guards::tests::a_guards_test_result_comes_from_its_tracked_record_and_newest_run",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-073",
      "requirement": "R-2",
      "test": "guards::tests::a_guard_whose_test_no_item_tracks_reads_unproven",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-073",
      "requirement": "R-3",
      "test": "guards::tests::a_refusal_row_is_appended_with_its_guard_caller_and_scope",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-073",
      "requirement": "R-3",
      "test": "guards::tests::a_refused_command_is_cut_and_its_secrets_redacted",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-073",
      "requirement": "R-3",
      "test": "local_mode::a_refused_queue_run_appears_under_its_guard",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-073",
      "requirement": "R-4",
      "test": "tests::the_guard_denies_even_when_the_refusal_log_cannot_be_written",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-073",
      "requirement": "R-5",
      "test": "hookhealth::tests::each_finding_names_its_hook_point",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-073",
      "requirement": "R-5",
      "test": "guards::tests::hook_health_comes_from_the_newest_snapshot_with_its_age",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-073",
      "requirement": "R-6",
      "test": "local_mode::guards_json_matches_the_route",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-073",
      "requirement": "R-6",
      "test": "dispatch::tests::the_guards_route_serves_the_catalogue_with_the_last_refusal",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-073",
      "requirement": "R-7",
      "test": "attention::tests::a_red_guard_is_one_counted_decision_of_the_person",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-073",
      "requirement": "R-7",
      "test": "web::check_failing_guard_band_names_the_guard_and_its_test",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-073",
      "requirement": "R-8",
      "test": "web::check_guards_panel_says_each_guards_state_and_evidence",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-073",
      "requirement": "R-8",
      "test": "web::check_guards_are_read_through_the_cache_by_tag",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-073",
      "requirement": "R-9",
      "test": "web::check_autonomy_line_names_delegations_verdicts_items_and_what_was_done",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-073",
      "requirement": "R-9",
      "test": "web::check_autonomy_line_warns_while_a_delegation_ends_soon",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-073",
      "requirement": "R-10",
      "test": "guards::tests::refusals_are_recorded_and_read_within_budget",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-077",
      "requirement": "R-1",
      "test": "index::tests::deleting_the_index_changes_no_answer",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-077",
      "requirement": "R-2",
      "test": "index::tests::a_new_commit_is_indexed_incrementally",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-077",
      "requirement": "R-3",
      "test": "index::tests::a_reset_or_rebase_rebuilds",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-077",
      "requirement": "R-3",
      "test": "index::tests::a_corrupt_index_is_rebuilt_and_the_read_still_answers",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-077",
      "requirement": "R-4",
      "test": "index::tests::killed_mid_update_recovers",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-077",
      "requirement": "R-5",
      "test": "index::tests::index_answers_equal_file_answers_over_random_histories",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-077",
      "requirement": "R-6",
      "test": "index::tests::readers_never_wait_on_the_writer",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-077",
      "requirement": "R-7",
      "test": "index::perf::page_reads_flat_across_history_length",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-077",
      "requirement": "R-8",
      "test": "index::perf::full_build_on_this_board",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-077",
      "requirement": "R-9",
      "test": "ci::the_release_binary_links_no_database_library",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-077",
      "requirement": "R-10",
      "test": "index::tests::every_read_route_declares_its_inputs",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-077",
      "requirement": "R-10",
      "test": "index::tests::a_change_to_a_slice_refreshes_every_answer_that_reads_it",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-077",
      "requirement": "R-11",
      "test": "index::tests::an_undeclared_read_route_fails_naming_it",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-080",
      "requirement": "R-1",
      "test": "reviewgroups::tests::no_item_is_in_two_rows_of_a_group",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-080",
      "requirement": "R-1",
      "test": "reviewgroups::tests::a_delegated_row_carries_each_verdict_as_a_part",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-080",
      "requirement": "R-1",
      "test": "reviewgroups::tests::a_decision_on_a_merged_row_sends_each_part",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-080",
      "requirement": "R-1",
      "test": "web::check_inbox_manual_row_does_not_repeat_its_item",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-080",
      "requirement": "R-2",
      "test": "reviewgroups::tests::delegated_verdicts_are_a_digest_and_never_counted",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-080",
      "requirement": "R-2",
      "test": "attention::tests::delegated_verdicts_never_count_in_needs_you",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-080",
      "requirement": "R-2",
      "test": "web::check_inbox_digest_counts_since_the_last_look",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-080",
      "requirement": "R-2",
      "test": "web::check_inbox_digest_marks_are_quiet_and_keep_all_takes_the_shown_rows",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-080",
      "requirement": "R-2",
      "test": "web::check_inbox_digest_is_one_card_per_delegation_with_a_spot_check",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-080",
      "requirement": "R-3",
      "test": "web::check_inbox_warns_of_a_delegation_ending",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-080",
      "requirement": "R-3",
      "test": "reviewgroups::tests::ratify_stays_a_counted_decision_group",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-080",
      "requirement": "R-3",
      "test": "web::check_inbox_names_a_failing_guard_above_the_groups",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-080",
      "requirement": "R-4",
      "test": "web::check_inbox_manual_row_offers_passed_and_failed",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-080",
      "requirement": "R-4",
      "test": "web::check_inbox_row_verdict_asks_first_with_the_check",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-080",
      "requirement": "R-4",
      "test": "web::check_inbox_row_shows_its_primary_verb_and_folds_the_rest",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-080",
      "requirement": "R-5",
      "test": "reviewgroups::tests::every_pill_has_its_facet",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-080",
      "requirement": "R-5",
      "test": "web::check_inbox_pill_filter_is_or_within_a_facet_and_across_facets_and",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-080",
      "requirement": "R-5",
      "test": "web::check_inbox_pill_filter_lives_in_the_url",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-080",
      "requirement": "R-5",
      "test": "web::check_inbox_select_all_takes_the_filtered_rows",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-080",
      "requirement": "R-6",
      "test": "reviewgroups::tests::every_approve_row_has_one_state_pill",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-080",
      "requirement": "R-6",
      "test": "web::check_inbox_approve_subheadings_follow_the_state_order",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-080",
      "requirement": "R-7",
      "test": "web::check_inbox_selection_bar_count_equals_what_is_sent",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-080",
      "requirement": "R-7",
      "test": "web::check_inbox_hidden_selected_rows_are_counted_apart_and_never_sent",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-080",
      "requirement": "R-7",
      "test": "web::check_review_prepared_rows_arrive_unselected",
      "state": "planned",
      "written": true
    },
    {
      "code": "FTR-080",
      "requirement": "R-8",
      "test": "web::check_inbox_dialog_lists_every_row_it_sends",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-080",
      "requirement": "R-8",
      "test": "web::check_inbox_dialog_holds_focus_and_escape_cancels",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-080",
      "requirement": "R-9",
      "test": "reviewgroups::tests::withdraw_maps_each_action_to_its_withdrawal",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-080",
      "requirement": "R-9",
      "test": "write::tests::an_undo_withdraws_each_verdict_in_one_commit",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-080",
      "requirement": "R-9",
      "test": "review_groups::twelve_confirmed_checks_and_one_undone_from_the_monitor",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-080",
      "requirement": "R-9",
      "test": "web::check_inbox_toast_offers_undo_for_ten_seconds",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-080",
      "requirement": "R-9",
      "test": "web::check_inbox_just_decided_rows_undo_one",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-080",
      "requirement": "R-10",
      "test": "origin::tests::withdrawing_a_manual_result_is_the_persons_own",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-080",
      "requirement": "R-11",
      "test": "reviewgroups::tests::a_group_counts_its_rows_of_the_release_being_cut",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-080",
      "requirement": "R-11",
      "test": "web::check_inbox_opens_on_the_release_being_cut",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-080",
      "requirement": "R-11",
      "test": "web::check_inbox_unknown_group_says_so",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-080",
      "requirement": "R-11",
      "test": "web::check_inbox_remembers_the_last_group",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-080",
      "requirement": "R-12",
      "test": "reviewgroups::tests::every_group_and_signoff_has_a_title_from_the_glossary",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-080",
      "requirement": "R-12",
      "test": "review_groups::groups_are_titled_alike_on_two_processes",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-080",
      "requirement": "R-12",
      "test": "web::check_inbox_tab_shows_title_and_term",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-080",
      "requirement": "R-13",
      "test": "web::check_inbox_help_shows_once_until_dismissed",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-080",
      "requirement": "R-13",
      "test": "web::check_inbox_rows_do_not_repeat_sentences",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-080",
      "requirement": "R-14",
      "test": "web::check_inbox_keys_move_select_and_ask",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-080",
      "requirement": "R-15",
      "test": "web::check_inbox_retired_toggle_lists_retired_checks",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-080",
      "requirement": "R-15",
      "test": "web::check_inbox_reopen_withdraws_a_retirement",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-080",
      "requirement": "R-16",
      "test": "web::check_inbox_rows_stack_at_390",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-080",
      "requirement": "R-17",
      "test": "review_groups::the_inbox_slices_stay_within_their_byte_budget",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-080",
      "requirement": "R-17",
      "test": "web::check_inbox_renders_200_rows_within_budget",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-080",
      "requirement": "R-18",
      "test": "web::check_inbox_is_keyboard_and_screen_reader_friendly",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-080",
      "requirement": "R-18",
      "test": "web::check_ui_uses_tokens_only",
      "state": "planned",
      "written": true
    },
    {
      "code": "FTR-080",
      "requirement": "R-18",
      "test": "web::check_contrast_pairs",
      "state": "planned",
      "written": true
    },
    {
      "code": "FTR-080",
      "requirement": "R-19",
      "test": "readiness::tests::no_gate_waits_on_a_keep_of_delegated_verdicts",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-080",
      "requirement": "R-19",
      "test": "web::check_inbox_digest_never_ages_into_a_warning",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-080",
      "requirement": "R-20",
      "test": "web::check_inbox_badge_counts_decisions_only_and_shows_the_digest_apart",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-081",
      "requirement": "R-2",
      "test": "monitor_reads::an_items_manual_standing_is_read_alone",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-081",
      "requirement": "R-3",
      "test": "web::check_item_page_shows_a_retired_check_apart",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-081",
      "requirement": "R-3",
      "test": "web::check_item_page_names_who_judged_a_manual_check",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-081",
      "requirement": "R-4",
      "test": "export::tests::a_retired_check_says_so_in_the_brief",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-081",
      "requirement": "R-4",
      "test": "export::tests::a_brief_without_retired_checks_is_unchanged",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-081",
      "requirement": "R-5",
      "test": "monitor_reads::retired_checks_are_listed_with_their_reason",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-081",
      "requirement": "R-6",
      "test": "view_daemon::manual_standings_meet_their_budget",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-087",
      "requirement": "R-1",
      "test": "where_json_asks_for_code_prefixes_with_family_map",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-087",
      "requirement": "R-2",
      "test": "family_map_shares_def_for_bug_and_defect",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-087",
      "requirement": "R-3",
      "test": "setup_sets_codes_before_first_item",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-087",
      "requirement": "R-4",
      "test": "saved_code_map_offered_first",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-108",
      "requirement": "R-1",
      "test": "lessons::tests::an_enforced_lesson_keeps_its_check_and_its_record",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-108",
      "requirement": "R-2",
      "test": "lessons::tests::an_enforced_lesson_is_not_surfaced_and_does_not_decay",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-108",
      "requirement": "R-3",
      "test": "lessons::tests::a_lesson_whose_test_vanished_is_active_again",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-108",
      "requirement": "R-4",
      "test": "lessons::tests::an_unenforced_pitfall_is_listed_until_it_names_a_check_or_a_reason",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-108",
      "requirement": "R-5",
      "test": "cli_a_lesson_is_enforced_by_a_check_and_reopens_when_the_check_vanishes",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-110",
      "requirement": "R-1",
      "test": "prepared::tests::a_manual_check_keeps_its_evidence_and_its_source",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-112",
      "requirement": "R-1",
      "test": "gates::tests::a_small_feature_path_asks_only_for_its_own_conditions",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-112",
      "requirement": "R-2",
      "test": "gates::tests::a_small_feature_that_names_a_doc_meets_the_full_doc_gates",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-113",
      "requirement": "R-1",
      "test": "setupquestions::tests::the_question_set_is_the_core_set_plus_the_process_and_packs",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-113",
      "requirement": "R-2",
      "test": "setupquestions::tests::one_answers_file_gives_the_same_board_twice",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-113",
      "requirement": "R-3",
      "test": "setupquestions::tests::survey_and_conversation_answers_write_the_same_file",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-113",
      "requirement": "R-4",
      "test": "setupquestions::tests::detection_proposes_the_same_answers_every_run",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-113",
      "requirement": "R-6",
      "test": "cli_init_without_answers_prints_the_survey_address_and_waits_for_enter",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-113",
      "requirement": "R-7",
      "test": "setupquestions::tests::setup_wait_returns_with_the_question_and_reason_the_survey_raised",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-113",
      "requirement": "R-8",
      "test": "setupquestions::tests::the_agent_may_write_only_agent_drafted_fields",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-113",
      "requirement": "R-9",
      "test": "setupquestions::tests::a_reply_changes_the_survey_only_through_declared_effects",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-113",
      "requirement": "R-10",
      "test": "setupquestions::tests::apply_lists_each_agreement_with_its_source_and_skips_unconfirmed_ones",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-113",
      "requirement": "R-11",
      "test": "setupquestions::tests::conversation_mode_asks_the_survey_questions_in_the_same_order",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-114",
      "requirement": "R-1",
      "test": "flowsession::tests::a_session_resumes_at_its_step_after_a_restart",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-114",
      "requirement": "R-2",
      "test": "flowsession::tests::an_event_on_an_old_revision_is_refused_with_the_current_state",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-114",
      "requirement": "R-3",
      "test": "flowsession::tests::session_wait_returns_one_event_with_its_allowed_answers",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-114",
      "requirement": "R-4",
      "test": "flowsession::tests::an_answer_the_event_does_not_allow_is_refused",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-114",
      "requirement": "R-5",
      "test": "flowsession::tests::steps_without_an_agent_go_on_and_agent_steps_say_they_wait",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-114",
      "requirement": "R-6",
      "test": "flowsession::tests::server_and_conversation_runs_give_the_same_log",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-114",
      "requirement": "R-7",
      "test": "flowsession::tests::init_from_an_agent_connects_it_and_keeps_the_request_before_the_first_step",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-114",
      "requirement": "R-8",
      "test": "hooks::tests::an_agent_starting_beside_an_open_setup_session_joins_it",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-114",
      "requirement": "R-9",
      "test": "hooks::tests::a_chat_message_during_setup_is_answered_with_the_session_address",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-114",
      "requirement": "R-10",
      "test": "flowsession::tests::apply_hands_the_agent_a_summary_and_the_starting_request",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-114",
      "requirement": "R-11",
      "test": "flowsession::tests::conversation_mode_shows_only_the_session_steps",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-114",
      "requirement": "R-12",
      "test": "flowsession::tests::an_open_session_writes_nothing_to_the_board_until_apply",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-115",
      "requirement": "R-1",
      "test": "readiness::tests::the_agent_queue_names_each_held_step_with_its_command_and_what_it_unblocks",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-115",
      "requirement": "R-2",
      "test": "cli_session_start_and_stop_name_the_agents_queue",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-115",
      "requirement": "R-3",
      "test": "readiness::tests::a_decision_is_offered_once_its_last_held_step_is_done",
      "state": "planned",
      "written": false
    },
    {
      "code": "MNT-021",
      "requirement": "R-1",
      "test": "a_test_board_under_a_kanbanr_marker_is_refused_before_the_cli_runs",
      "state": "planned",
      "written": false
    },
    {
      "code": "MNT-021",
      "requirement": "R-2",
      "test": "testpaths::tests::paths_compare_equal_across_verbatim_and_linked_forms",
      "state": "planned",
      "written": false
    },
    {
      "code": "MNT-021",
      "requirement": "R-3",
      "test": "readiness::tests::the_stage_entry_fixture_commits_docs_before_the_move",
      "state": "planned",
      "written": false
    },
    {
      "code": "MNT-022",
      "requirement": "R-1",
      "test": "store::tests::any_item_survives_a_save_and_a_load",
      "state": "planned",
      "written": false
    },
    {
      "code": "MNT-022",
      "requirement": "R-2",
      "test": "store::tests::any_sequence_of_moves_follows_the_allowed_transitions",
      "state": "planned",
      "written": false
    },
    {
      "code": "MNT-022",
      "requirement": "R-3",
      "test": "report::tests::derived_counts_match_a_direct_count_of_any_history",
      "state": "planned",
      "written": false
    },
    {
      "code": "MNT-023",
      "requirement": "R-1",
      "test": "architecture::tests::crate_dependencies_follow_the_declared_layers",
      "state": "planned",
      "written": false
    },
    {
      "code": "MNT-023",
      "requirement": "R-2",
      "test": "architecture::tests::the_monitor_writes_only_through_the_verdict_entry_points",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-033",
      "requirement": "R-3",
      "test": "web::baseline",
      "state": "planned",
      "written": false
    },
    {
      "code": "FTR-078",
      "requirement": "R-20",
      "test": "web::check_ui_uses_tokens_only",
      "state": "planned",
      "written": true
    },
    {
      "code": "FTR-078",
      "requirement": "R-20",
      "test": "web::check_contrast_pairs",
      "state": "planned",
      "written": true
    },
    {
      "code": "MNT-019",
      "requirement": "R-1",
      "test": "web::check_needs_you_in_delegated_mode_reads_yours_decided_held",
      "state": "planned",
      "written": true
    },
    {
      "code": "MNT-019",
      "requirement": "R-1",
      "test": "web::check_card_shows_delegated_gaps_as_claudes",
      "state": "planned",
      "written": true
    },
    {
      "code": "DOC-007",
      "requirement": "R-7",
      "test": "ci::workflows/Every page is in the table of contents",
      "state": "planned",
      "written": false
    },
    {
      "code": "FEAT-058",
      "requirement": "R-3",
      "test": "integration::image_boots_and_serves",
      "state": "planned",
      "written": false
    },
    {
      "code": "FEAT-067",
      "requirement": "R-1",
      "test": "daemon_reports_whether_it_accepts_writes",
      "state": "planned",
      "written": false
    },
    {
      "code": "FEAT-067",
      "requirement": "R-2",
      "test": "daemon_lists_what_is_waiting_for_agreement",
      "state": "planned",
      "written": false
    },
    {
      "code": "FEAT-067",
      "requirement": "R-3",
      "test": "approving_through_the_daemon_is_the_same_approval",
      "state": "planned",
      "written": false
    },
    {
      "code": "FEAT-067",
      "requirement": "R-4",
      "test": "approving_through_the_daemon_is_the_same_approval",
      "state": "planned",
      "written": false
    },
    {
      "code": "FEAT-067",
      "requirement": "R-5",
      "test": "approving_through_the_daemon_is_the_same_approval",
      "state": "planned",
      "written": false
    },
    {
      "code": "FEAT-084",
      "requirement": "R-4",
      "test": "release.yml verify-install: the published one-liner installs and serves the monitor in a clean container",
      "state": "planned",
      "written": false
    },
    {
      "code": "FEAT-087",
      "requirement": "R-1",
      "test": "release.yml verify-install: the published one-liner installs and serves the monitor in a clean container",
      "state": "planned",
      "written": false
    },
    {
      "code": "FEAT-088",
      "requirement": "R-7",
      "test": "release.yml: the binary names the commit it was built from, and is neither dirty nor unknown",
      "state": "planned",
      "written": false
    },
    {
      "code": "FEAT-088",
      "requirement": "R-6",
      "test": "ci.yml: cargo tree -p kanbanr-cli -e normal -i rustls",
      "state": "planned",
      "written": false
    },
    {
      "code": "FEAT-089",
      "requirement": "R-4",
      "test": "ci.yml installers: the scripts pin https on request and redirect",
      "state": "planned",
      "written": false
    },
    {
      "code": "FEAT-090",
      "requirement": "R-1",
      "test": "docs: every file under src is listed in SUMMARY.md, and every SUMMARY entry exists",
      "state": "planned",
      "written": false
    },
    {
      "code": "FEAT-090",
      "requirement": "R-2",
      "test": "docs: the split parts account for every line of the originals",
      "state": "planned",
      "written": false
    },
    {
      "code": "FEAT-090",
      "requirement": "R-4",
      "test": "web: npm run check:docs over docs/src",
      "state": "planned",
      "written": false
    },
    {
      "code": "MNT-004",
      "requirement": "R-6",
      "test": "ci::supply-chain/The SBOMs build and are valid CycloneDX",
      "state": "planned",
      "written": false
    },
    {
      "code": "MNT-004",
      "requirement": "R-7",
      "test": "ci::supply-chain/cargo deny (licences, bans, sources, advisories)",
      "state": "planned",
      "written": false
    }
  ],
  "failing": [
    {
      "code": "DEF-079",
      "requirement": "R-1",
      "test": "image: a serving monitor reports healthy",
      "state": "red",
      "written": false
    },
    {
      "code": "DEF-012",
      "requirement": "R-1",
      "test": "git_doctor_no_integrate_role_status_past_build_is_clean",
      "state": "red",
      "written": true
    },
    {
      "code": "DEF-052",
      "requirement": "R-1",
      "test": "release_plan_route_matches_promote",
      "state": "red",
      "written": true
    },
    {
      "code": "DEF-052",
      "requirement": "R-1",
      "test": "monitor_promote_matches_cli",
      "state": "red",
      "written": true
    },
    {
      "code": "DEF-052",
      "requirement": "R-1",
      "test": "release_notes_route_reads_and_saves_with_the_daemons_repository",
      "state": "red",
      "written": true
    },
    {
      "code": "FEAT-056",
      "requirement": "R-1",
      "test": "cli_git_guardrails_in_a_scratch_repo",
      "state": "red",
      "written": true
    },
    {
      "code": "FEAT-056",
      "requirement": "R-2",
      "test": "cli_git_guardrails_in_a_scratch_repo",
      "state": "red",
      "written": true
    },
    {
      "code": "FEAT-056",
      "requirement": "R-4",
      "test": "cli_git_guardrails_in_a_scratch_repo",
      "state": "red",
      "written": true
    },
    {
      "code": "FEAT-056",
      "requirement": "R-5",
      "test": "cli_git_guardrails_in_a_scratch_repo",
      "state": "red",
      "written": true
    },
    {
      "code": "FEAT-056",
      "requirement": "R-6",
      "test": "cli_git_guardrails_in_a_scratch_repo",
      "state": "red",
      "written": true
    },
    {
      "code": "FEAT-059",
      "requirement": "R-1",
      "test": "cli_event_log_is_committed_with_the_change",
      "state": "red",
      "written": true
    },
    {
      "code": "FEAT-059",
      "requirement": "R-2",
      "test": "cli_event_log_is_committed_with_the_change",
      "state": "red",
      "written": true
    },
    {
      "code": "FEAT-129",
      "requirement": "R-1",
      "test": "the_monitor_is_served_from_the_binary_with_no_ui_dir",
      "state": "red",
      "written": true
    },
    {
      "code": "FEAT-183",
      "requirement": "R-2",
      "test": "promote_candidate_creates_branch",
      "state": "red",
      "written": true
    },
    {
      "code": "FEAT-183",
      "requirement": "R-3",
      "test": "promote_production_cuts_tags_merges",
      "state": "red",
      "written": true
    },
    {
      "code": "FEAT-184",
      "requirement": "R-3",
      "test": "patch_release_reports_forward_merge",
      "state": "red",
      "written": true
    },
    {
      "code": "FEAT-185",
      "requirement": "R-2",
      "test": "monitor_promote_matches_cli",
      "state": "red",
      "written": true
    },
    {
      "code": "FEAT-190",
      "requirement": "R-1",
      "test": "integrate_merges_item_branch",
      "state": "red",
      "written": true
    },
    {
      "code": "FEAT-200",
      "requirement": "R-10",
      "test": "check:diagram-lint",
      "state": "red",
      "written": false
    },
    {
      "code": "FEAT-200",
      "requirement": "R-14",
      "test": "check:diagram-review",
      "state": "red",
      "written": false
    },
    {
      "code": "FEAT-200",
      "requirement": "R-14",
      "test": "check:api-types",
      "state": "red",
      "written": false
    },
    {
      "code": "FEAT-200",
      "requirement": "R-15",
      "test": "check:diagram-review",
      "state": "red",
      "written": false
    },
    {
      "code": "FEAT-200",
      "requirement": "R-15",
      "test": "check:markdown",
      "state": "red",
      "written": false
    },
    {
      "code": "FEAT-203",
      "requirement": "R-1",
      "test": "check:docs",
      "state": "red",
      "written": false
    },
    {
      "code": "FEAT-208",
      "requirement": "R-1",
      "test": "promote_through_the_daemon_uses_the_repository_it_was_started_in",
      "state": "red",
      "written": true
    },
    {
      "code": "FEAT-208",
      "requirement": "R-1",
      "test": "monitor_promote_matches_cli",
      "state": "red",
      "written": true
    },
    {
      "code": "FEAT-212",
      "requirement": "R-3",
      "test": "promote_production_cuts_tags_merges",
      "state": "red",
      "written": true
    },
    {
      "code": "FEAT-212",
      "requirement": "R-12",
      "test": "release_plan_route_matches_promote",
      "state": "red",
      "written": true
    },
    {
      "code": "FEAT-217",
      "requirement": "R-7",
      "test": "check:markdown",
      "state": "red",
      "written": false
    }
  ],
  "unproven_finished_requirements": [
    "DEF-019/R-9",
    "DEF-020/R-5",
    "DEF-026/R-10",
    "DEF-052/R-1",
    "FEAT-056/R-4",
    "FEAT-056/R-6",
    "FEAT-058/R-3",
    "FEAT-059/R-1",
    "FEAT-059/R-2",
    "FEAT-067/R-1",
    "FEAT-067/R-2",
    "FEAT-067/R-3",
    "FEAT-067/R-4",
    "FEAT-067/R-5",
    "FEAT-084/R-3",
    "FEAT-084/R-4",
    "FEAT-087/R-1",
    "FEAT-088/R-7",
    "FEAT-088/R-6",
    "FEAT-089/R-4",
    "FEAT-090/R-1",
    "FEAT-090/R-2",
    "FEAT-090/R-3",
    "FEAT-090/R-4",
    "FEAT-090/R-5",
    "FEAT-090/R-6",
    "FEAT-090/R-7",
    "FEAT-092/R-2",
    "FEAT-092/R-3",
    "FEAT-092/R-4",
    "FEAT-095/R-2",
    "FEAT-095/R-3",
    "FEAT-129/R-1",
    "FEAT-183/R-2",
    "FEAT-183/R-3",
    "FEAT-184/R-3",
    "FEAT-185/R-2",
    "FEAT-190/R-1",
    "FEAT-203/R-1",
    "FEAT-208/R-1",
    "FTR-018/R-12",
    "FTR-018/R-13",
    "FTR-020/R-7",
    "FTR-021/R-7",
    "FTR-021/R-8",
    "FTR-022/R-6",
    "FTR-022/R-11",
    "FTR-023/R-7",
    "FTR-024/R-10",
    "FTR-024/R-11",
    "FTR-025/R-6",
    "FTR-034/R-5",
    "MNT-004/R-6",
    "MNT-004/R-8"
  ],
  "manual": {
    "total": 309,
    "open": 109,
    "per_item": {
      "DEF-013": 2,
      "DEF-019": 1,
      "DEF-020": 1,
      "DEF-022": 1,
      "DEF-026": 1,
      "DEF-027": 1,
      "DEF-028": 1,
      "DEF-029": 1,
      "DEF-031": 1,
      "DEF-045": 1,
      "DEF-075": 1,
      "DEF-082": 1,
      "DEF-106": 1,
      "DEF-113": 1,
      "DOC-008": 2,
      "FEAT-084": 1,
      "FEAT-090": 4,
      "FEAT-092": 3,
      "FEAT-095": 2,
      "FEAT-150": 2,
      "FEAT-216": 1,
      "FTR-002": 1,
      "FTR-004": 1,
      "FTR-005": 1,
      "FTR-006": 1,
      "FTR-013": 1,
      "FTR-018": 2,
      "FTR-019": 1,
      "FTR-020": 2,
      "FTR-021": 2,
      "FTR-022": 5,
      "FTR-023": 2,
      "FTR-024": 2,
      "FTR-025": 1,
      "FTR-026": 2,
      "FTR-030": 1,
      "FTR-032": 1,
      "FTR-033": 1,
      "FTR-034": 1,
      "FTR-035": 1,
      "FTR-038": 1,
      "FTR-040": 1,
      "FTR-041": 1,
      "FTR-043": 1,
      "FTR-046": 1,
      "FTR-047": 1,
      "FTR-048": 1,
      "FTR-049": 1,
      "FTR-055": 1,
      "FTR-061": 1,
      "FTR-068": 1,
      "FTR-069": 1,
      "FTR-070": 1,
      "FTR-071": 1,
      "FTR-073": 1,
      "FTR-076": 1,
      "FTR-078": 1,
      "FTR-080": 3,
      "FTR-081": 5,
      "FTR-087": 1,
      "FTR-110": 1,
      "MNT-001": 1,
      "MNT-004": 4,
      "MNT-011": 1,
      "MNT-012": 1,
      "MNT-018": 1,
      "MNT-019": 1,
      "SPK-002": 12,
      "SPK-004": 1,
      "SPK-006": 1
    },
    "per_release": {
      "v0.10.0": 13,
      "v0.4.0": 1,
      "v0.5.0": 2,
      "v0.6.0": 38,
      "v0.8.0": 25,
      "v0.9.0": 18,
      "v1.0.0": 2
    },
    "walkthrough_open": 33
  },
  "undefined": {
    "pre_charter": [
      "FEAT-001",
      "FEAT-002",
      "FEAT-003",
      "FEAT-005",
      "FEAT-006",
      "FEAT-007",
      "FEAT-008",
      "FEAT-009",
      "FEAT-010",
      "FEAT-011",
      "FEAT-012",
      "FEAT-013",
      "FEAT-015",
      "FEAT-016",
      "FEAT-017",
      "FEAT-020",
      "FEAT-021",
      "FEAT-022",
      "FEAT-023",
      "FEAT-025",
      "FEAT-026",
      "FEAT-027",
      "FEAT-028",
      "FEAT-029",
      "FEAT-030",
      "FEAT-031",
      "FEAT-032",
      "FEAT-033",
      "FEAT-034",
      "FEAT-035",
      "FEAT-036",
      "FEAT-037",
      "FEAT-038",
      "FEAT-039",
      "FEAT-040",
      "FEAT-041",
      "FEAT-042",
      "FEAT-043",
      "FEAT-044",
      "FEAT-045",
      "FEAT-046",
      "FEAT-047",
      "FEAT-048",
      "FEAT-049",
      "FEAT-050",
      "FEAT-051"
    ],
    "since_charter": []
  },
  "ops": [
    {
      "op": "test.state",
      "feature": "DEF-081",
      "requirement": "R-13",
      "test": "memo::tests::a_code_repository_read_is_restamped_by_its_head_and_every_thirty_seconds",
      "state": "planned",
      "checked_rev": ""
    },
    {
      "op": "test.state",
      "feature": "DEF-010",
      "requirement": "R-1",
      "test": "help_prints_usage_and_runs_nothing",
      "state": "planned",
      "checked_rev": ""
    },
    {
      "op": "test.state",
      "feature": "DEF-010",
      "requirement": "R-2",
      "test": "unknown_argument_is_refused_and_runs_nothing",
      "state": "planned",
      "checked_rev": ""
    },
    {
      "op": "test.state",
      "feature": "DEF-010",
      "requirement": "R-3",
      "test": "ci_local_sh_passes_help_through",
      "state": "planned",
      "checked_rev": ""
    },
    {
      "op": "test.state",
      "feature": "DOC-007",
      "requirement": "R-1",
      "test": "test_guides::PipelineTests::every_guide_with_releases_links_the_pipeline_page",
      "state": "planned",
      "checked_rev": ""
    },
    {
      "op": "test.state",
      "feature": "DOC-007",
      "requirement": "R-2",
      "test": "test_guides::PipelineTests::the_pipeline_page_covers_each_topic",
      "state": "planned",
      "checked_rev": ""
    },
    {
      "op": "test.state",
      "feature": "DOC-007",
      "requirement": "R-3",
      "test": "test_guides::WordingTests::no_guide_names_a_host",
      "state": "planned",
      "checked_rev": ""
    },
    {
      "op": "test.state",
      "feature": "DOC-007",
      "requirement": "R-4",
      "test": "test_guides::ExampleTests::first_item_prompts_describe_a_person",
      "state": "planned",
      "checked_rev": ""
    },
    {
      "op": "test.state",
      "feature": "DOC-007",
      "requirement": "R-4",
      "test": "test_guides::ExampleTests::every_with_claude_guide_explains_the_interface_question",
      "state": "planned",
      "checked_rev": ""
    },
    {
      "op": "test.state",
      "feature": "DOC-007",
      "requirement": "R-5",
      "test": "test_guides::SkillTests::the_skill_asks_the_interface_question",
      "state": "planned",
      "checked_rev": ""
    },
    {
      "op": "test.state",
      "feature": "DOC-007",
      "requirement": "R-6",
      "test": "test_guides::SkillTests::the_skill_designs_a_pipeline_in_the_guides_order",
      "state": "planned",
      "checked_rev": ""
    },
    {
      "op": "test.state",
      "feature": "DOC-007",
      "requirement": "R-7",
      "test": "test_guides::PipelineTests::the_index_and_summary_list_the_pipeline_page",
      "state": "planned",
      "checked_rev": ""
    },
    {
      "op": "test.state",
      "feature": "DOC-010",
      "requirement": "R-2",
      "test": "ProcessTests.every_sprint_guide_says_a_manual_check_comes_before_docs_folded",
      "state": "planned",
      "checked_rev": ""
    },
    {
      "op": "test.state",
      "feature": "FEAT-117",
      "requirement": "R-2",
      "test": "doctor_is_phase_aware",
      "state": "planned",
      "checked_rev": ""
    },
    {
      "op": "test.state",
      "feature": "FEAT-178",
      "requirement": "R-1",
      "test": "release::ui_bundle_attached",
      "state": "planned",
      "checked_rev": ""
    },
    {
      "op": "test.state",
      "feature": "FEAT-200",
      "requirement": "R-10",
      "test": "scripts/check-diagram-lint.mjs",
      "state": "planned",
      "checked_rev": ""
    },
    {
      "op": "test.state",
      "feature": "FEAT-200",
      "requirement": "R-14",
      "test": "scripts/check-diagram-review.mjs",
      "state": "planned",
      "checked_rev": ""
    },
    {
      "op": "test.state",
      "feature": "FEAT-200",
      "requirement": "R-18",
      "test": "diagrams_valid",
      "state": "planned",
      "checked_rev": ""
    },
    {
      "op": "test.state",
      "feature": "FEAT-203",
      "requirement": "R-2",
      "test": "monitor_diagrams_render_with_pele",
      "state": "planned",
      "checked_rev": ""
    },
    {
      "op": "test.state",
      "feature": "FTR-032",
      "requirement": "R-1",
      "test": "web check: the Unscheduled filter keeps only items with no sprint",
      "state": "planned",
      "checked_rev": ""
    },
    {
      "op": "test.state",
      "feature": "FTR-032",
      "requirement": "R-2",
      "test": "web check: a project without sprints shows no Sprint filter",
      "state": "planned",
      "checked_rev": ""
    },
    {
      "op": "test.state",
      "feature": "MNT-004",
      "requirement": "R-1",
      "test": "test_check_supply_chain::UnlockedCargoTests::an_unlocked_cargo_build_is_reported",
      "state": "planned",
      "checked_rev": ""
    },
    {
      "op": "test.state",
      "feature": "MNT-004",
      "requirement": "R-1",
      "test": "test_check_supply_chain::UnlockedCargoTests::locked_and_exempt_commands_pass",
      "state": "planned",
      "checked_rev": ""
    },
    {
      "op": "test.state",
      "feature": "MNT-004",
      "requirement": "R-1",
      "test": "test_check_supply_chain::RepoTests::this_repository_passes",
      "state": "planned",
      "checked_rev": ""
    },
    {
      "op": "test.state",
      "feature": "MNT-004",
      "requirement": "R-2",
      "test": "test_check_supply_chain::NpmTests::npm_install_is_reported",
      "state": "planned",
      "checked_rev": ""
    },
    {
      "op": "test.state",
      "feature": "MNT-004",
      "requirement": "R-2",
      "test": "test_check_supply_chain::NpmTests::npm_install_global_passes",
      "state": "planned",
      "checked_rev": ""
    },
    {
      "op": "test.state",
      "feature": "MNT-004",
      "requirement": "R-3",
      "test": "test_check_supply_chain::SbomTests::a_valid_cyclonedx_file_passes",
      "state": "planned",
      "checked_rev": ""
    },
    {
      "op": "test.state",
      "feature": "MNT-004",
      "requirement": "R-3",
      "test": "test_check_supply_chain::SbomTests::an_empty_or_wrong_format_sbom_is_rejected",
      "state": "planned",
      "checked_rev": ""
    },
    {
      "op": "test.state",
      "feature": "MNT-004",
      "requirement": "R-3",
      "test": "test_check_supply_chain::WorkflowTests::release_workflow_builds_and_attaches_sboms",
      "state": "planned",
      "checked_rev": ""
    },
    {
      "op": "test.state",
      "feature": "MNT-004",
      "requirement": "R-4",
      "test": "test_check_supply_chain::WorkflowTests::attestation_steps_are_pinned_and_switchable",
      "state": "planned",
      "checked_rev": ""
    },
    {
      "op": "test.state",
      "feature": "MNT-004",
      "requirement": "R-5",
      "test": "test_check_supply_chain::WorkflowTests::image_push_carries_sbom_and_provenance",
      "state": "planned",
      "checked_rev": ""
    },
    {
      "op": "test.state",
      "feature": "SPK-001",
      "requirement": "R-6",
      "test": "position::tests::read_position_10k_files_is_measured",
      "state": "planned",
      "checked_rev": ""
    }
  ]
}

```
