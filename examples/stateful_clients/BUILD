load("@rules_python//python:defs.bzl", "py_binary", "py_library", "py_test")
load("//corp/common/build_defs:helpshort_test.bzl", "helpshort_test")
load("//third_party/bazel_rules/rules_python/python:py_binary.bzl", "py_binary")
load("//third_party/bazel_rules/rules_python/python:py_library.bzl", "py_library")

package(
    default_applicable_licenses = ["//:package_license"],
    default_visibility = ["//visibility:private"],
)

licenses(["notice"])

py_binary(
    name = "emnist_fedavg_main",
    srcs = ["emnist_fedavg_main.py"],
    type_checking = True,
    deps = [
        ":stateful_fedavg_tf",
        ":stateful_fedavg_tff",
        "//tensorflow_federated",
        "@pypi//absl_py",
        "@pypi//keras",
        "@pypi//numpy",
        "@pypi//tensorflow",
    ],
)

helpshort_test(
    name = "emnist_fedavg_main_helpshort_test",
    srcs = [":emnist_fedavg_main"],
    visibility = ["//visibility:private"],
)

py_library(
    name = "stateful_fedavg_tf",
    srcs = ["stateful_fedavg_tf.py"],
    type_checking = True,
    deps = [
        "//tensorflow_federated",
        "@pypi//tensorflow",
    ],
)

py_library(
    name = "stateful_fedavg_tff",
    srcs = ["stateful_fedavg_tff.py"],
    type_checking = True,
    deps = [
        ":stateful_fedavg_tf",
        "//tensorflow_federated",
        "@federated_language//federated_language",
        "@pypi//numpy",
        "@pypi//tensorflow",
    ],
)

py_test(
    name = "stateful_fedavg_test",
    size = "medium",
    srcs = ["stateful_fedavg_test.py"],
    deps = [
        ":stateful_fedavg_tf",
        ":stateful_fedavg_tff",
        "//tensorflow_federated",
        "@pypi//absl_py",
        "@pypi//keras",
        "@pypi//numpy",
        "@pypi//tensorflow",
    ],
)
