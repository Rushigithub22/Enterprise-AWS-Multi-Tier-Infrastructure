# AWS Auto Scaling – Application Capacity Management

## 1. Overview

This document explains the Auto Scaling architecture used in the Enterprise AWS Cloud Infrastructure and Multi-Tier Application Deployment project.

Amazon EC2 Auto Scaling automatically manages the number of application EC2 instances according to the configured capacity settings and scaling policies.

The project uses an Auto Scaling Group (ASG) across two private subnets in separate Availability Zones.

The ASG works with an EC2 Launch Template and an Application Load Balancer target group to maintain application capacity and distribute traffic across registered instances.

## 2. Auto Scaling Architecture

```mermaid
flowchart TB
    LT[EC2 Launch Template]
    ASG[Auto Scaling Group]
    Policy[Target Tracking Policy<br/>Average CPU – 50%]
    CW[CloudWatch EC2 Metrics]
    TG[Application Target Group]
    ALB[Application Load Balancer]

    subgraph VPC["enterprise-project-vpc"]
        subgraph AZA["Availability Zone – ap-south-1a"]
            SubnetA[Private Subnet A]
            AppA[Application EC2 A]
            SubnetA --> AppA
        end

        subgraph AZB["Availability Zone – ap-south-1b"]
            SubnetB[Private Subnet B]
            AppB[Application EC2 B]
            SubnetB --> AppB
        end
    end

    LT --> ASG
    ASG --> AppA
    ASG --> AppB
    CW --> Policy
    Policy --> ASG
    ASG --> TG
    ALB --> TG
    TG --> AppA
    TG --> AppB
```

## 3. Auto Scaling Group Configuration

**Name:** `enterprise-project-asg`

The Auto Scaling Group manages application EC2 instances across the two private subnets.

| Setting | Value |
|---|---|
| Name | enterprise-project-asg |
| Launch Template | enterprise-app-template |
| Minimum capacity | 2 |
| Desired capacity | 2 |
| Maximum capacity | 4 |
| Subnets | enterprise-private-a and enterprise-private-b |
| Health check type | Elastic Load Balancing |
| Target Group | enterprise-app-tg |
| Scaling policy | Target tracking |
| CPU target | 50% |
| Instance warmup | 300 seconds |

The minimum capacity maintains at least two instances under normal ASG operation.

The desired capacity specifies the number of instances the group attempts to maintain.

The maximum capacity limits the number of instances the group can launch through its scaling operations.

## 4. Launch Template Integration

The Auto Scaling Group uses the EC2 Launch Template named `enterprise-app-template`.

The Launch Template defines:
- Amazon Linux 2023.
- EC2 instance type.
- Key pair.
- Application Security Group.
- No public IP assignment.
- User Data for Apache installation and startup.

Using a Launch Template helps maintain consistent configuration when new application instances are launched.

## 5. Availability Zone Distribution

The ASG uses two private subnets:

| Subnet | Availability Zone |
|---|---|
| enterprise-private-a | ap-south-1a |
| enterprise-private-b | ap-south-1b |

This allows application instances to be distributed across two Availability Zones.

Distributing instances across Availability Zones helps reduce dependence on a single zone.

## 6. Scaling Policy – Target Tracking

The project uses a target tracking scaling policy based on average EC2 CPU utilization.

**Target:** 50% Average CPU utilization.

The policy adjusts the number of application instances to maintain CPU utilization near the configured target.

### Scale-Out

When application demand increases and average CPU utilization remains above the target, Auto Scaling can launch additional instances.

### Scale-In

When demand decreases and average CPU utilization remains below the target, Auto Scaling can reduce the number of instances, subject to the configured minimum capacity.

### Capacity Limits

| Condition | Expected ASG behavior |
|---|---|
| Capacity below minimum | Maintain at least minimum capacity |
| Increased demand | Scale out when policy conditions are met |
| Reduced demand | Scale in when policy conditions are met |
| Maximum capacity reached | Do not exceed maximum capacity through the ASG scaling policy |

Actual scaling timing depends on CloudWatch metrics, policy evaluation, instance warmup, and AWS service behavior.

## 7. Health Checks

The project uses Elastic Load Balancing health checks for the Auto Scaling Group.

The target group checks application availability through HTTP on port 80 using the configured root path `/`.

Health checks help identify application instances that should not continue receiving normal application traffic.

Auto Scaling can replace instances that are considered unhealthy according to the ASG health-check configuration.

## 8. Instance Warmup

The configured instance warmup period is 300 seconds.

Warmup gives newly launched instances time to initialize before their metrics are fully considered for certain scaling decisions.

The application initialization script installs and starts Apache.

## 9. Auto Scaling Traffic Flow

1. A user sends a request to the Application Load Balancer.
2. The ALB forwards traffic to the target group.
3. The target group routes requests to healthy registered instances.
4. CloudWatch collects EC2 CPU utilization metrics.
5. The target tracking policy evaluates the scaling requirement.
6. Auto Scaling launches or terminates instances within the configured capacity limits.
7. New instances are registered with the target group.

## 10. Scaling Validation

The project includes a scale-out and scale-in validation process.

### Scale-Out Test

1. Open the EC2 Auto Scaling Groups console.
2. Select `enterprise-project-asg`.
3. Review the current desired capacity.
4. Increase desired capacity from 2 to 3 for a controlled test.
5. Wait for the additional instance to launch.
6. Verify that it enters the InService state.
7. Check that the new instance registers with the target group.
8. Confirm that the target group reports healthy status.

### Scale-In Test

1. Return to the Auto Scaling Group.
2. Reduce desired capacity from 3 to 2.
3. Wait for the scaling activity to complete.
4. Verify that the group returns to two InService instances.
5. Confirm that the remaining targets are healthy.

The project implementation reported a successful scale-in test from three instances to two.

## 11. Auto Scaling Validation Checklist

- [ ] Auto Scaling Group exists.
- [ ] Correct Launch Template is selected.
- [ ] Minimum capacity is 2.
- [ ] Desired capacity is 2.
- [ ] Maximum capacity is 4.
- [ ] Both private subnets are selected.
- [ ] Target group is attached.
- [ ] Elastic Load Balancing health checks are enabled.
- [ ] Target tracking policy is configured.
- [ ] Average CPU target is 50%.
- [ ] Instance warmup is 300 seconds.
- [ ] Application instances reach InService status.
- [ ] Target group reports healthy instances.
- [ ] Scale-out behavior has been tested.
- [ ] Scale-in behavior has been tested.

## 12. Benefits of Auto Scaling

- Automatically adjusts application capacity.
- Helps maintain the configured minimum number of instances.
- Supports application availability across multiple Availability Zones.
- Integrates with the Application Load Balancer.
- Reduces the need for manual instance management.
- Supports changing application demand.

## 13. Possible Production Improvements

The following are potential improvements, not claims about the current implementation:

- Use predictive scaling for workloads with predictable patterns.
- Configure instance refresh for controlled Launch Template updates.
- Add scaling notifications.
- Review scaling cooldown and warmup behavior.
- Use multiple scaling metrics where appropriate.
- Test recovery during an Availability Zone disruption.

---

**Project:** Enterprise AWS Cloud Infrastructure and Multi-Tier Application Deployment  
**AWS Region:** ap-south-1  
**Auto Scaling Group:** enterprise-project-asg  
**Documentation Status:** In Progress