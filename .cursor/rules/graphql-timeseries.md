# GraphQL Time Series API Usage

This rule covers how to query time series data through GraphQL in IrisX App SDK using PromQL (Prometheus Query Language).

## Query Structure

### Range Query (time series data)

```graphql
query GetTimeSeriesData($assetId: ID!, $start: DateTime!, $end: DateTime!, $step: Duration!) {
  asset(id: $assetId) {
    timeSeries {
      rangeQuery(query: "metric_name", start: $start, end: $end, step: $step) {
        data {
          ... on TimeSeriesMatrixData {
            result {
              values {
                timestamp
                value
              }
            }
          }
        }
      }
    }
  }
}
```

### Instant Query (single point in time)

```graphql
query GetInstantData($assetId: ID!, $time: DateTime!) {
  asset(id: $assetId) {
    timeSeries {
      instantQuery(query: "metric_name", time: $time) {
        data {
          ... on TimeSeriesVectorData {
            result {
              value {
                timestamp
                value
              }
            }
          }
        }
      }
    }
  }
}
```

## Common Metrics

### Machine Insights (Possible Insights, not all assets will have all Insights)

- `machine_insight_ac_average_frequency`
- `machine_insight_ac_average_phase_to_neutral_rms_voltage`
- `machine_insight_ac_average_phase_to_phase_rms_voltage`
- `machine_insight_ac_average_rms_current`
- `machine_insight_accelerometer_x_axis`
- `machine_insight_accelerometer_y_axis`
- `machine_insight_accelerometer_z_axis`
- `machine_insight_ac_phase_l1_active_power`
- `machine_insight_ac_phase_l1_frequency`
- `machine_insight_ac_phase_l1_l2_rms_voltage`
- `machine_insight_ac_phase_l1_netural_rms_voltage`
- `machine_insight_ac_phase_l1_neutral_rms_voltage`
- `machine_insight_ac_phase_l1_rms_current`
- `machine_insight_ac_phase_l2_active_power`
- `machine_insight_ac_phase_l2_frequency`
- `machine_insight_ac_phase_l2_l3_rms_voltage`
- `machine_insight_ac_phase_l2_netural_rms_voltage`
- `machine_insight_ac_phase_l2_neutral_rms_voltage`
- `machine_insight_ac_phase_l2_rms_current`
- `machine_insight_ac_phase_l3_active_power`
- `machine_insight_ac_phase_l3_frequency`
- `machine_insight_ac_phase_l3_l1_rms_voltage`
- `machine_insight_ac_phase_l3_netural_rms_voltage`
- `machine_insight_ac_phase_l3_neutral_rms_voltage`
- `machine_insight_ac_phase_l3_rms_current`
- `machine_insight_ac_total_active_power`
- `machine_insight_ac_total_apparent_power`
- `machine_insight_ac_total_power_factor`
- `machine_insight_ac_total_reactive_power`
- `machine_insight_ac_total_relative_active_power_load_percentage`
- `machine_insight_ac_total_relative_apparent_power_load_percentage`
- `machine_insight_ac_total_relative_load_percentage`
- `machine_insight_actual_engine_percent_torque`
- `machine_insight_after_treatment_diesel_exhaust_fluid_concentration`
- `machine_insight_after_treatment_diesel_exhaust_fluid_tank_level`
- `machine_insight_after_treatment_diesel_exhaust_fluid_tank_temperature`
- `machine_insight_after_treatment_diesel_particulate_filter_active_regeneration_state`
- `machine_insight_after_treatment_diesel_particulate_filter_active_regeneration_status`
- `machine_insight_after_treatment_diesel_particulate_filter_ash_load_percent`
- `machine_insight_after_treatment_diesel_particulate_filter_differential_pressure`
- `machine_insight_after_treatment_diesel_particulate_filter_intake_temperature`
- `machine_insight_after_treatment_diesel_particulate_filter_passive_regeneration_status`
- `machine_insight_after_treatment_diesel_particulate_filter_soot_load_percent`
- `machine_insight_after_treatment_diesel_particulate_filter_state`
- `machine_insight_after_treatment_diesel_particulate_filter_status`
- `machine_insight_after_treatment_diesel_particulate_filter_time_since_last_active_regeneration`
- `machine_insight_aftertreatment_diesel_particulate_filter_time_to_next_active_regeneration`
- `machine_insight_after_treatment_exhaust_temperature`
- `machine_insight_aftertreatment_scr_time_since_last_cleaning_event`
- `machine_insight_altitude`
- `machine_insight_ambient_air_temperature`
- `machine_insight_average_load_factor_last_24`
- `machine_insight_barometric_pressure`
- `machine_insight_battery_charge_cycles_count`
- `machine_insight_battery_charger_cumulative_input_energy`
- `machine_insight_battery_charger_input_current`
- `machine_insight_battery_charger_input_current_limit`
- `machine_insight_battery_charger_input_voltage`
- `machine_insight_battery_charger_output_current`
- `machine_insight_battery_charger_output_current_limit`
- `machine_insight_battery_charger_output_voltage`
- `machine_insight_battery_charger_power_line_state`
- `machine_insight_battery_charger_state`
- `machine_insight_battery_cumulative_discharged_energy`
- `machine_insight_battery_current`
- `machine_insight_battery_potential`
- `machine_insight_battery_remaining_charge_time`
- `machine_insight_battery_remaining_run_time`
- `machine_insight_battery_state_of_charge_percent`
- `machine_insight_battery_state_of_health_percent`
- `machine_insight_battery_temperature`
- `machine_insight_cumulative_active_regeneration_hours`
- `machine_insight_cumulative_co2_emissions`
- `machine_insight_cumulative_engine_hours`
- `machine_insight_cumulative_idle_hours`
- `machine_insight_cumulative_idle_non_operating_hours`
- `machine_insight_cumulative_load_count`
- `machine_insight_cumulative_moving_hours`
- `machine_insight_cumulative_operating_hours`
- `machine_insight_cumulative_payload_totals`
- `machine_insight_cumulative_productive_hours`
- `machine_insight_diesel_particulate_filter_active_regeneration_inhibited_due_to_inhibit_switch`
- `machine_insight_engine_air_filter_differential_pressure`
- `machine_insight_engine_coolant_level`
- `machine_insight_engine_coolant_pressure`
- `machine_insight_engine_coolant_temperature`
- `machine_insight_engine_exhaust_temperature`
- `machine_insight_engine_fuel_delivery_pressure`
- `machine_insight_engine_fuel_filter_differential_pressure`
- `machine_insight_engine_fuel_rate`
- `machine_insight_engine_fuel_temperature`
- `machine_insight_engine_intake_air_pressure`
- `machine_insight_engine_intake_air_temperature`
- `machine_insight_engine_intake_manifold_pressure`
- `machine_insight_engine_intake_manifold_temperature`
- `machine_insight_engine_intercooler_temperature`
- `machine_insight_engine_oil_filter_differential_pressure`
- `machine_insight_engine_oil_level`
- `machine_insight_engine_oil_pressure`
- `machine_insight_engine_oil_temperature`
- `machine_insight_engine_percent_load_at_current_speed`
- `machine_insight_engine_speed`
- `machine_insight_engine_status`
- `machine_insight_engine_total_fuel_used`
- `machine_insight_engine_total_idle_fuel_used`
- `machine_insight_engine_trip_fuel`
- `machine_insight_exhaust_system_high_temperature_lamp_command`
- `machine_insight_fuel_level`
- `machine_insight_fuel_tank_capacity`
- `machine_insight_fuel_used_last_24`
- `machine_insight_generator_total_kw_hours_export`
- `machine_insight_hydraulic_oil_filter_restriction_switch`
- `machine_insight_hydraulic_oil_level`
- `machine_insight_hydraulic_pressure`
- `machine_insight_hydraulic_temperature`
- `machine_insight_impact`
- `machine_insight_maximum_speed_last_24`
- `machine_insight_operation_status`
- `machine_insight_payload`
- `machine_insight_payload_percentage`
- `machine_insight_payload_temperature`
- `machine_insight_pitch_angle`
- `machine_insight_platform_elevated`
- `machine_insight_platform_height`
- `machine_insight_platform_height_percent`
- `machine_insight_platform_stowed`
- `machine_insight_rescue_mode_active`
- `machine_insight_road_surface_temperature`
- `machine_insight_roll_angle`
- `machine_insight_seat_belt_switch`
- `machine_insight_speed`
- `machine_insight_stabilizers_deployed`
- `machine_insight_total_power_take_off_hours`
- `machine_insight_total_vehicle_distance`
- `machine_insight_transmission_oil_temperature`
- `machine_insight_water_in_fuel_indicator`
- `machine_insight_wheel_based_vehicle_speed`

## PromQL Examples via GraphQL

### Calculate daily increases

```graphql
query IncreaseOperatingHours($assetId: ID!, $start: DateTime!, $end: DateTime!, $step: Duration!) {
  asset(id: $assetId) {
    timeSeries {
      rangeQuery(query: "increase(machine_insight_cumulative_operating_hours[1d])", start: $start, end: $end, step: $step) {
        data {
          ... on TimeSeriesMatrixData {
            result {
              values {
                timestamp
                value
              }
            }
          }
        }
      }
    }
  }
}
```

### Filter with conditions

```graphql
query HighFuelConsumption($assetId: ID!, $start: DateTime!, $end: DateTime!, $step: Duration!) {
  asset(id: $assetId) {
    timeSeries {
      rangeQuery(query: "increase(machine_insight_engine_total_fuel_used[1d]) > 13", start: $start, end: $end, step: $step) {
        data {
          ... on TimeSeriesMatrixData {
            result {
              values {
                timestamp
                value
              }
            }
          }
        }
      }
    }
  }
}
```

### Combine metrics

```graphql
query FuelWithHighIdle($assetId: ID!, $start: DateTime!, $end: DateTime!, $step: Duration!) {
  asset(id: $assetId) {
    timeSeries {
      rangeQuery(query: "(increase(machine_insight_engine_total_fuel_used[1d]) > 13) and (increase(machine_insight_engine_total_idle_hours[1d]) > 4)", start: $start, end: $end, step: $step) {
        data {
          ... on TimeSeriesMatrixData {
            result {
              values {
                timestamp
                value
              }
            }
          }
        }
      }
    }
  }
}
```

## Key Points

- **Always use fragments** for both `TimeSeriesMatrixData` and `TimeSeriesVectorData`
- **Use PromQL functions** like `increase()`, `rate()`, `avg_over_time()`
- **Filter at query level** with operators: `>`, `<`, `>=`, `<=`, `==`, `!=`
- **Time windows** use brackets: `[1d]`, `[1h]`, `[15m]`
- **Step intervals**: Choose based on data granularity needed
- **Timestamps** are Unix timestamps in seconds
- **Values** are returned as strings, convert to numbers as needed
