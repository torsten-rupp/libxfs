include(GNUInstallDirs)

# compile
add_library(xfs
  cache.c
  crc32.c
  defer_item.c
  gen_crc32table.c
  init.c
  kmem.c
  linux.c
  list_sort.c
  logitem.c
  radix-tree.c
  rdwr.c
  trans.c
  util.c
  xfs_ag_resv.c
  xfs_alloc.c
  xfs_alloc_btree.c
  xfs_attr.c
  xfs_attr_leaf.c
  xfs_attr_remote.c
  xfs_bit.c
  xfs_bmap.c
  xfs_bmap_btree.c
  xfs_btree.c
  xfs_da_btree.c
  xfs_da_format.c
  xfs_defer.c
  xfs_dir2.c
  xfs_dir2_block.c
  xfs_dir2_data.c
  xfs_dir2_leaf.c
  xfs_dir2_node.c
  xfs_dir2_sf.c
  xfs_dquot_buf.c
  xfs_ialloc.c
  xfs_ialloc_btree.c
  xfs_iext_tree.c
  xfs_inode_buf.c
  xfs_inode_fork.c
  xfs_log_rlimit.c
  xfs_refcount.c
  xfs_refcount_btree.c
  xfs_rmap.c
  xfs_rmap_btree.c
  xfs_rtbitmap.c
  xfs_sb.c
  xfs_symlink_remote.c
  xfs_trans_resv.c
  xfs_types.c
)

if (UNIX)
  if     (${CMAKE_SYSTEM_NAME} MATCHES "freebsd")
    target_sources(xfs
      PRIVATE freebsd.c
    )
  elseif (${CMAKE_SYSTEM_NAME} MATCHES "irix")
    target_sources(xfs
      PRIVATE irix.c
    )
  endif()
elseif (APPLE)
  target_sources(xfs
    PRIVATE darwin.c
  )
elseif (WIN32)
  target_sources(xfs
  )
endif()

target_compile_definitions(xfs
  PRIVATE _GNU_SOURCE
  PRIVATE _FILE_OFFSET_BITS=64
)

target_include_directories(xfs
  PRIVATE ../include
  PRIVATE .
)

# install
install(TARGETS xfs
)
