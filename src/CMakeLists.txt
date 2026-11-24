# SPDX-FileCopyrightText: 2026 Volker Krause <vkrause@kde.org>
# SPDX-License-Identifier: BSD-2-Clause

if(Qt6Core_VERSION VERSION_GREATER_EQUAL 6.13.0)
    add_subdirectory(permissions)
endif()
add_subdirectory(positioning)
