# 🚀 Smart Elevator Control System

title Smart Elevator Control
BUILDING{
  building_id int (pk)
  building_no int OPTIONAL
  building_name varchar
  location varchar
  type Enum('Mall','Hostpital','offices')
  total floors int
  created_at datetime
  update_at datetime
}

FLOOR{
  floor_id int(pk)
  floor_number int
  floor_name varchar
  building_id int (fk)
  created_at datetime
  update_at datetime
}

ZONES{
  zone_id int(pk)
  building_id int(fk)
  zone_name varchar
  floor_id int(fk)
  start_zone_from int
  end_zone_no int
  created_at datetime
  update_at datetime
}

ELEVATOR_SHAFT{
  shaft_id int(pk)
  building_id int(fk)
  shaft_number int
  created_at datetime
  update_at datetime
}

ELEVATOR{
  elevator_id int(pk)
  zone_id int(fk)
  shaft_id (fk)
  elevator_number int
  created_at datetime
  update_at datetime
}

FLOOR_REQUEST {
request_id int(pk)
building_id int(fk)
start_floor_id int(fk)
end_floor_id int(fk)
request_time datetime
status Enum('pending', 'assigned', 'completed')
created_at datetime
update_at datetime
}

RIDE_ASSIGNMENT{
assignment_id int(pk)
request_id int(fk)
elevator_id int(fk)
assigned_time datetime
created_at datetime
update_at datetime
}

RIDE_LOG{
ride_log_id int(pk)
elevator_id int(fk)
request_id int(fk)
start_time datetime
end_time datetime
status Enum('request','assigned','reached','midway')
created_at datetime
update_at datetime
}

ELEVATOR_STATUS{
status_id int(PK)
elevator_id int(FK)
current_floor_id int(FK)
status Enum('idle', 'moving', 'maintenance')
last_updated datetime
created_at datetime
update_at datetime
}
MAINTENANCE_RECORD{
maintenance_id int(PK)
elevator_id int(FK)
start_time datetime
end_time datetime
description varchar
status Enum('scheduled','in_progress','completed','cancalled')
created_at datetime
update_at datetime
}

BUILDING.building_id < FLOOR.building_id
BUILDING.building_id < ZONES.building_id
BUILDING.building_id < ELEVATOR_SHAFT.building_id
BUILDING.building_id < FLOOR_REQUEST.building_id

FLOOR.floor_id < ZONES.floor_id
FLOOR.floor_id - FLOOR_REQUEST.start_floor_id
FLOOR.floor_id - FLOOR_REQUEST.end_floor_id
FLOOR.floor_id - ELEVATOR_STATUS.current_floor_id

ELEVATOR_SHAFT.shaft_id - ELEVATOR.shaft_id

ZONES.zone_id < ELEVATOR.zone_id

ELEVATOR.elevator_id - ELEVATOR_STATUS.elevator_id
ELEVATOR.elevator_id < RIDE_ASSIGNMENT.elevator_id
ELEVATOR.elevator_id < RIDE_LOG.elevator_id
ELEVATOR.elevator_id < MAINTENANCE_RECORD.elevator_id

FLOOR_REQUEST.request_id - RIDE_ASSIGNMENT.request_id
FLOOR_REQUEST.request_id - RIDE_LOG.request_id

RIDE_ASSIGNMENT.assignment_id - RIDE_LOG.ride_log_id

