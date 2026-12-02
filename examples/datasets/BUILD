load("@rules_python//python:defs.bzl", "py_binary")
load("//third_party/bazel_rules/rules_python/python:py_binary.bzl", "py_binary")

package(
    default_applicable_licenses = ["//:package_license"],
    default_visibility = ["//visibility:private"],
)

licenses(["notice"])

py_binary(
    name = "load_flair",
    srcs = ["load_flair.py"],
    type_checking = True,
    deps = [
        "//tensorflow_federated",
        "@pypi//absl_py",
    ],
)
