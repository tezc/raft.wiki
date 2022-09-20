Breaking changes after https://github.com/RedisLabs/raft/pull/108.


1- https://github.com/RedisLabs/raft/pull/114

Callback signature change: Added `void *user_data`

```c
typedef int (
*raft_send_timeoutnow_f
)   (
    raft_server_t* raft,
    void *user_data,
    raft_node_t* node
    );
```

2- https://github.com/RedisLabs/raft/pull/118

Combined `raft_persist_vote_f` and `raft_persist_term_f` into a single callback: `raft_persist_metadata_f`

```c
typedef int (
*raft_persist_metadata_f
)   (
    raft_server_t *raft,
    void *user_data,
    raft_term_t term,
    raft_node_id_t vote
    );
```

3- https://github.com/RedisLabs/raft/pull/121

- `raft_load_snapshot_f()`: Changed order of arguments `term` and `index` to be inline with `raft_begin_load_snapshot()`
  (it was the common source of a bug in our tests. e.g. mixing term and index by mistake causes hard to find bugs)
```c
typedef int (
*raft_load_snapshot_f
)   (
    raft_server_t* raft,
    void *user_data,
    raft_term_t snapshot_term,
    raft_index_t snapshot_index
);
```

4- https://github.com/RedisLabs/raft/pull/127

- Signature change: `raft_log_f()` callback will not pass `node_id_t` anymore. (Reasoning: Not all log lines are related with a node)

```c
typedef void (
*raft_log_f
)    (
    raft_server_t* raft,
    void *user_data,
    const char *buf
    );
```

5- https://github.com/RedisLabs/raft/pull/129

Deleted `raft_set_snapshot_metadata()` API function.

In https://github.com/RedisLabs/raft/pull/118, we introduced `raft_restore_snapshot()`  which makes `raft_set_snapshot_metadata()` obsolete. 


6- https://github.com/RedisLabs/raft/pull/129

Changed signature of callback:

```c
int (*pop) (void *log, raft_index_t from_idx);
```

Deleted API function:

```c
int raft_pop_entry(raft_server_t* me);
```

7- https://github.com/RedisLabs/raft/pull/141

Moved internal functions into the private API (raft_private.h). Application is supposed to include "raft.h" only. 

8- Please see how to restore the state after a restart: https://github.com/RedisLabs/raft/blob/master/docs/Using.md#restore-state-after-a-restart

See how to configure libraft from snapshot: https://github.com/RedisLabs/raft/blob/master/docs/Using.md#restoring-from-snapshot
