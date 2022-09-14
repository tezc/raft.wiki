1- https://github.com/RedisLabs/raft/pull/114

Callback signature change, added `void *user_data`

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

- raft_load_snapshot_f(): Changed order of arguments term and index to be inline with raft_begin_load_snapshot()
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

- raft_log_f() callback will not pass node_id_t anymore.
Sender and receiver will be part of the log line as you can see above.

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

Changed signature of:

```c
int (*pop) (void *log, raft_index_t from_idx);
```

Deleted API function:

```c
int raft_pop_entry(raft_server_t* me);
```